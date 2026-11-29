# DevOps — Application de Gestion des Projets

![CI](https://github.com/meryaaam/3ACC2-DevOps/actions/workflows/ci.yml/badge.svg)

Application **Spring Boot** (backend) + **Angular** (frontend) + **MySQL**, accompagnée d'une chaîne **DevOps complète** :
build Maven, analyse SonarQube, pipeline Jenkins (CI/CD), images Docker publiées sur Docker Hub, déploiement automatique,
monitoring Prometheus/Grafana, GitHub Actions et déploiement Kubernetes (k3s + Minikube).

> Projet individuel — module DevOps, classe **3ACC2**.

---

## 📑 Sommaire

1. [Architecture](#-architecture)
2. [Fonctionnalités DevOps](#-fonctionnalités-devops)
3. [Stack technique](#-stack-technique)
4. [Structure du dépôt](#-structure-du-dépôt)
5. [Démarrage rapide](#-démarrage-rapide)
6. [URLs et ports](#-urls-et-ports)
7. [Application : modèle et endpoints REST](#-application--modèle-et-endpoints-rest)
8. [Docker](#-docker)
9. [Maven](#-maven)
10. [SonarQube](#-sonarqube)
11. [Jenkins (CI/CD)](#-jenkins-cicd)
12. [GitHub Actions](#-github-actions)
13. [Webhook GitHub + ngrok](#-webhook-github--ngrok)
14. [Monitoring : Prometheus + Grafana](#-monitoring--prometheus--grafana)
15. [Kubernetes](#-kubernetes)
16. [Problèmes rencontrés et solutions](#-problèmes-rencontrés-et-solutions)

---

## 🏗 Architecture

```mermaid
flowchart LR
    DEV[Développeur] -->|git push / PR| GH[GitHub]
    GH -->|webhook via ngrok| JK[Jenkins]
    GH -->|push / PR| GHA[GitHub Actions]

    subgraph CI["Jenkins pipeline"]
        JK --> B[Checkout] --> C[Build Maven] --> T[Tests + JaCoCo] --> S[SonarQube<br/>Quality Gate]
        S --> DB[Docker build] --> P[Push Docker Hub] --> D[Deploy<br/>docker compose]
    end

    P --> HUB[(Docker Hub)]
    D --> APP

    subgraph APP["Conteneurs (réseau gp-net)"]
        FE[Frontend<br/>Angular + nginx] -->|/api proxy| BE[Backend<br/>Spring Boot]
        BE --> MY[(MySQL 8.4<br/>volume)]
    end

    PR[Prometheus] -->|/actuator/prometheus| BE
    GF[Grafana] --> PR
    HUB --> K8S[Kubernetes<br/>k3s VM / Minikube]
```

---

## ✅ Fonctionnalités DevOps

| Domaine | Ce qui est en place |
|---|---|
| **Conteneurisation** | Dockerfiles **multi-stage** (backend : Maven → JRE ; frontend : Node → nginx), `docker-compose` avec **volume**, **réseau** et **healthchecks** |
| **Build** | Maven : `clean`, `compile`, `test`, `package`, `install` (exécutés en conteneur, aucun JDK requis sur le poste) |
| **Qualité** | SonarQube en Docker, `sonar-maven-plugin`, couverture **JaCoCo**, **Quality Gate** bloquante dans le pipeline |
| **CI/CD Jenkins** | Jenkins **as Code** (JCasC + Job DSL), outils JDK/Maven, credentials, pipeline 7 étapes jusqu'au **déploiement automatique** |
| **Règles de pipeline** | Jenkins ne construit que **`main`** et les **pull requests ouvertes** ; seuls `main` et le job local **publient et déploient** |
| **Robustesse** | **Verrou de déploiement** (un seul déploiement à la fois), **tags d'images uniques** (`main-5`, `PR-3-2`), retry du checkout |
| **Registry** | Images publiées sur **Docker Hub** (`<tag de build>` + `latest`) |
| **Déclenchement** | **Webhook GitHub** exposé via **ngrok** (build instantané) + scan périodique de secours |
| **Notifications** | Emails HTML (succès / échec avec log / corrigé) via Gmail SMTP |
| **CI cloud** | **GitHub Actions** : build + tests backend (service MySQL), build frontend, vérification des images Docker |
| **Monitoring** | Spring Boot **Actuator** + **Micrometer Prometheus**, **Prometheus**, **Grafana** (datasource et dashboards provisionnés) |
| **Orchestration** | Manifests **Kubernetes** (Namespace, Secret, ConfigMap, PVC, Deployments, Services, probes, initContainer, rolling update sans coupure) testés sur **k3s** (VM Ubuntu) et **Minikube** |

---

## 🛠 Stack technique

| Couche | Technologie |
|---|---|
| Backend | Spring Boot 4.1, Spring Data JPA, Spring Web MVC, Lombok, Java 17 |
| Frontend | Angular 22 (standalone components), servi par nginx |
| Base de données | MySQL 8.4 |
| Build | Maven 3.9, npm |
| Qualité | SonarQube Community, JaCoCo |
| CI/CD | Jenkins LTS (JCasC, Job DSL, Multibranch), GitHub Actions |
| Conteneurs | Docker, Docker Compose, Docker Hub |
| Monitoring | Actuator, Micrometer, Prometheus, Grafana |
| Orchestration | Kubernetes (k3s, Minikube), Kustomize |
| Tunnel | ngrok |

---

## 📁 Structure du dépôt

```
.
├── backend/                     # API Spring Boot
│   ├── src/                     # entity / repository / service / controller
│   ├── Dockerfile               # multi-stage : Maven -> JRE 17
│   └── pom.xml                  # + actuator, micrometer, jacoco, sonar
├── frontend/                    # Application Angular
│   ├── src/
│   ├── Dockerfile               # multi-stage : Node 24 -> nginx
│   └── nginx.conf               # SPA + proxy /entreprise, /equipe, /projet... -> backend
├── jenkins/
│   ├── Dockerfile               # Jenkins LTS + Docker CLI/Compose + Maven
│   ├── plugins.txt              # plugins installés
│   └── casc/jenkins.yaml        # Configuration as Code (outils, credentials, jobs, Sonar, email)
├── monitoring/
│   ├── prometheus.yml           # scrape backend:8080/actuator/prometheus
│   └── grafana/                 # datasource + dashboards (4701 JVM, 19004 Spring Boot)
├── k8s/                         # manifests Kubernetes (kubectl apply -k k8s/)
├── .github/workflows/ci.yml     # GitHub Actions
├── Jenkinsfile                  # pipeline CI/CD
├── docker-compose.yml           # application + monitoring
└── docker-compose.ci.yml        # SonarQube + Jenkins + ngrok
```

---

## 🚀 Démarrage rapide

Prérequis : **Docker Desktop** uniquement (Java, Maven et Node tournent dans des conteneurs).

```bash
# 1. Application + monitoring
docker compose up -d --build

# 2. Outils CI (SonarQube + Jenkins) — après avoir créé sonar.env et jenkins.env (voir ci-dessous)
docker compose -f docker-compose.ci.yml up -d --build

# 3. (optionnel) Tunnel ngrok pour le webhook GitHub
docker compose -f docker-compose.ci.yml --profile tunnel up -d ngrok
```

### Fichiers de secrets (non versionnés)

Les secrets ne sont **jamais** commités : `*.env` est dans `.gitignore`.

`sonar.env`
```
SONAR_TOKEN=squ_...
```

`jenkins.env`
```
JENKINS_ADMIN_PASSWORD=...
DOCKERHUB_USER=...
DOCKERHUB_TOKEN=dckr_pat_...
GITHUB_USER=...
GITHUB_TOKEN=github_pat_...        # Contents: Read-only, Pull requests: Read-only
SMTP_USER=...@gmail.com            # optionnel (emails)
SMTP_PASSWORD=...                  # mot de passe d'application Gmail
NOTIFY_EMAIL=...
NGROK_AUTHTOKEN=...                # optionnel (webhook)
```

---

## 🌐 URLs et ports

Les ports ont été choisis pour ne pas entrer en conflit avec d'autres services de la machine.

| Service | URL | Accès |
|---|---|---|
| Frontend (Angular) | http://localhost:4200 | — |
| Backend (API) | http://localhost:8082 | — |
| Actuator health | http://localhost:8082/actuator/health | — |
| MySQL | `localhost:3307` | root / root (dev) |
| SonarQube | http://localhost:9000 | admin / *(défini au 1er démarrage)* |
| Jenkins | http://localhost:8085 | admin / `JENKINS_ADMIN_PASSWORD` |
| Prometheus | http://localhost:9091 | — |
| Grafana | http://localhost:3002 | admin / admin (à changer) |
| ngrok inspector | http://localhost:4040 | — |
| Kubernetes (NodePort) | `http://<IP du nœud>:30080` (front), `:30082` (back) | — |

> Entre conteneurs, on utilise le **nom du service** (`mysql:3306`, `backend:8080`, `sonarqube:9000`, `prometheus:9090`) ;
> depuis le navigateur, on utilise `localhost` + le port publié.

---

## 🧩 Application : modèle et endpoints REST

| Entité | Description |
|---|---|
| `Entreprise` | Nom et adresse, regroupe plusieurs équipes |
| `Equipe` | Appartient à une entreprise, nom et spécialité, travaille sur plusieurs projets |
| `Projet` | Sujet de travail partagé entre plusieurs équipes |
| `ProjetDetaille` | Détails techniques : technologie, coût provisoire, date de début |

| Ressource | Endpoints |
|---|---|
| `/entreprise` | `GET /all`, `GET /get/{id}`, `POST /add`, `PUT /update`, `DELETE /delete/{id}` |
| `/equipe` | idem + `PUT /assign-entreprise/{equipeId}/{entrepriseId}`, `PUT /assign-projet/{equipeId}/{projetId}` |
| `/projet` | `GET /all`, `GET /get/{id}`, `POST /add`, `PUT /update`, `DELETE /delete/{id}` |
| `/projet-detaille` | idem + `PUT /assign-projet/{pdId}/{projetId}` |

Exemple :
```bash
curl -X POST http://localhost:8082/entreprise/add -H "Content-Type: application/json" \
     -d '{"nom":"Esprit","adresse":"Tunis"}'
curl http://localhost:8082/entreprise/all
```

---

## 🐳 Docker

**Backend** — `backend/Dockerfile` : étape 1 `maven:3.9.9-eclipse-temurin-17` (dépendances en cache, `mvn package`), étape 2 `eclipse-temurin:17-jre-alpine`, exécution en **utilisateur non-root**.

**Frontend** — `frontend/Dockerfile` : étape 1 `node:24-alpine` (`npm ci`, `ng build`), étape 2 `nginx:1.27-alpine`.
Les services Angular appellent `http://localhost:8080` ; à la construction de l'image ces URLs deviennent **relatives**
et nginx relaie les appels vers le conteneur `backend` (aucune modification du code source).

**docker-compose.yml**
- `mysql` : volume `mysql_data`, **healthcheck** `mysqladmin ping`
- `backend` : attend que MySQL soit *healthy* (`depends_on: condition: service_healthy`), configuration via variables `SPRING_DATASOURCE_*`
- `frontend`, `prometheus`, `grafana`
- réseau `gp-net`, nom de projet fixe (Jenkins met à jour les mêmes conteneurs)
- noms d'images surchargeables : `BACKEND_IMAGE`, `FRONTEND_IMAGE`, `IMAGE_TAG`

**Nommage des images** (`[nomprenom][classe][nomProjet]`) :
`meryaaaaam/meryamchouaiti3acc2gestionprojets-backend` et `…-frontend`.

```bash
docker compose ps
docker compose logs -f backend
docker compose down        # données conservées
docker compose down -v     # supprime aussi la base
```

---

## 📦 Maven

Maven s'exécute dans un conteneur (même réseau que MySQL, nécessaire au test `@SpringBootTest`) :

```powershell
# PowerShell, depuis backend/
function mvnd { docker run --rm --network 3acc2-meryamchouaiti_gp-net -v "${PWD}:/app" -v maven-repo:/root/.m2 -w /app `
  -e SPRING_DATASOURCE_URL="jdbc:mysql://mysql:3306/test_db?createDatabaseIfNotExist=true" `
  maven:3.9.9-eclipse-temurin-17 mvn -B @args }

mvnd clean      # supprime target/
mvnd compile    # compile src/main/java (Lombok)
mvnd test       # tests JUnit 5 + rapport JaCoCo
mvnd package    # jar exécutable Spring Boot
mvnd install    # copie le jar dans le dépôt local ~/.m2
```

---

## 🔍 SonarQube

- Lancé par `docker-compose.ci.yml` (volumes data/extensions/logs, healthcheck)
- `pom.xml` : `sonar-maven-plugin`, `jacoco-maven-plugin`, propriétés `sonar.projectKey`, `sonar.coverage.jacoco.xmlReportPaths`
- Token d'analyse stocké dans `sonar.env` (jamais dans le code)
- `sonar.core.serverBaseURL = http://localhost:9000` : Jenkins contacte `sonarqube:9000` mais les liens des rapports s'ouvrent dans le navigateur

```bash
mvn verify sonar:sonar -Dsonar.host.url=http://sonarqube:9000 -Dsonar.token=$SONAR_TOKEN
```

Résultat : **Quality Gate Passed**, 0 bug, 0 code smell, 0 % de duplication.

---

## 🔧 Jenkins (CI/CD)

### Jenkins as Code
L'image `jenkins/Dockerfile` contient Jenkins LTS, le **Docker CLI + Compose** (socket Docker de l'hôte) et **Maven 3.9.9**.
Toute la configuration est dans `jenkins/casc/jenkins.yaml`, appliquée à chaque démarrage :

- utilisateur admin, pas d'inscription, accès anonyme désactivé
- outils **JDK21** et **M3**
- serveur **SonarQube** + credential `sonar-token`
- credentials `dockerhub-creds`, `github-creds`, `smtp-creds` (valeurs lues depuis `jenkins.env`)
- configuration email (Gmail SMTP TLS)
- jobs créés par **Job DSL**

### Jobs
| Job | Source | Rôle |
|---|---|---|
| `gestionprojets-local` | dépôt local monté en lecture seule | tester le pipeline sans pousser |
| `gestionprojets-github` | GitHub (Multibranch, GitHub Branch Source) | **`main`** + **pull requests ouvertes** (`PR-*`) uniquement |

### Pipeline (`Jenkinsfile`)

```
Checkout → Build → Test → SonarQube → Docker build → Push Docker Hub → Deploy
```

| Étape | Détail |
|---|---|
| Checkout | `checkout scm` (3 tentatives en cas d'erreur réseau) |
| Build | `mvn clean compile` |
| Test | `mvn verify` (tests + JaCoCo + jar), rapports JUnit et jar archivés |
| SonarQube | `withSonarQubeEnv` + `sonar.qualitygate.wait=true` : **le build échoue si la Quality Gate échoue** |
| Docker build | images backend et frontend, tag `<branche>-<build>` + `latest` |
| Push Docker Hub | **uniquement `main`** (ou job local) — les PR ne publient jamais |
| Deploy | **uniquement `main`**, sous **verrou** `app-deploy`, `docker compose up -d` puis **smoke test** HTTP |
| Post | email HTML (SUCCESS / FAILURE avec log / FIXED), nettoyage des images |

---

## 🤖 GitHub Actions

`.github/workflows/ci.yml` — exécuté sur chaque push et chaque PR vers `main` :

| Job | Contenu |
|---|---|
| Backend | JDK 17 + cache Maven, **service MySQL 8.4**, `mvn verify`, artefacts (jar, rapports de tests et couverture) |
| Frontend | Node 24 + cache npm, `npm ci`, `ng build --configuration production`, artefact `dist/` |
| Docker | build des deux images (matrice, cache GHA), **sans push** |

Complémentarité : **GitHub Actions** = contrôle rapide dans le cloud (statut sur les commits/PR) ;
**Jenkins** = chaîne complète (Sonar, Docker Hub, déploiement) avec accès à l'environnement local.

---

## 🔔 Webhook GitHub + ngrok

GitHub ne peut pas joindre `localhost:8085` : le conteneur **ngrok** expose Jenkins en HTTPS public.

1. Démarrer le tunnel : `docker compose -f docker-compose.ci.yml --profile tunnel up -d ngrok`
2. Lire l'URL publique : http://localhost:4040
3. GitHub → *Settings → Webhooks → Add webhook*
   - Payload URL : `https://<url-ngrok>/github-webhook/`
   - Content type : `application/json`
   - Événements : **Pushes** et **Pull requests**

Un push ou l'ouverture d'une PR déclenche alors le build **instantanément** (un scan horaire reste actif en secours).

---

## 📊 Monitoring : Prometheus + Grafana

- **Backend** : `spring-boot-starter-actuator` + `micrometer-registry-prometheus`
  - endpoints exposés : `health`, `info`, `metrics`, `prometheus`
  - tag `application=backend`, histogrammes de latence HTTP
- **Prometheus** (`monitoring/prometheus.yml`) : scrape `backend:8080/actuator/prometheus` toutes les 15 s
- **Grafana** : datasource Prometheus et dashboards **provisionnés automatiquement**
  - **JVM (Micrometer)** — id 4701 : heap, threads, GC
  - **Spring Boot 3.x Statistics** — id 19004 : requêtes HTTP, latences, pool HikariCP

---

## 🚢 Kubernetes

Manifests dans `k8s/`, appliqués avec Kustomize :

| Fichier | Ressources |
|---|---|
| `00-namespace.yaml` | Namespace `gestionprojets` |
| `10-mysql.yaml` | Secret, PVC 1 Gi, Deployment (probes, stratégie `Recreate`), Service ClusterIP |
| `20-backend.yaml` | ConfigMap, Deployment **2 réplicas** (rolling update `maxUnavailable: 0`, **initContainer** qui attend MySQL, startup/readiness/liveness probes Actuator, `preStop` pour éviter les 502), Service NodePort 30082 |
| `30-frontend.yaml` | Deployment 2 réplicas (probes), Service NodePort 30080 |

```bash
kubectl apply -k k8s/
kubectl -n gestionprojets get pods,svc,pvc
kubectl -n gestionprojets scale deploy/backend --replicas=3          # scaling
kubectl -n gestionprojets rollout restart deploy/backend             # mise à jour sans coupure
kubectl -n gestionprojets rollout undo deploy/backend                # rollback
```

Testé sur deux clusters :
- **k3s** sur une VM Ubuntu 24.04 (VMware) — accès `http://<IP VM>:30080`
- **Minikube** (driver Docker, Windows) — `minikube service frontend -n gestionprojets`

Mise à jour sans coupure vérifiée : **200/200 requêtes réussies** pendant un redémarrage complet des pods backend.

---

## 🧯 Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| Ports 8080 / 3306 / 9090 / 3000 déjà utilisés | autres projets sur la machine | ports dédiés : 8082, 3307, 9091, 3002, 8085 |
| Warnings Lombok `@Builder will ignore the initializing expression` | listes `null` créées par le builder | `@Builder.Default` |
| Healthcheck SonarQube toujours *unhealthy* | `wget` absent de l'image | `curl` |
| Credentials Jenkins disparus au redémarrage | JCasC remplace toute la liste | tous les credentials déclarés dans JCasC (valeurs dans `jenkins.env`) |
| Configuration JCasC ignorée après rebuild | fichier copié dans le volume `jenkins_home` | configuration déplacée dans `/opt/casc` |
| Échec GitHub 403 | token sans permission *Contents* | fine-grained token *Contents: Read-only* |
| `Could not resolve host` dans Jenkins | DNS Docker instable | retry du checkout, cache Maven en volume |
| Liens `sonarqube:9000` inaccessibles depuis le navigateur | nom interne au réseau Docker | `sonar.core.serverBaseURL = http://localhost:9000` |
| Montages Prometheus/Grafana impossibles depuis Jenkins | chemins du workspace Jenkins inexistants sur l'hôte | le Deploy ne met à jour que `mysql backend frontend` |
| Deux déploiements simultanés (`No such container`) | builds parallèles de plusieurs branches | `lock('app-deploy')` + seul `main` déploie |
| Tag Docker écrasé par un autre job | numéros de build identiques entre jobs | tags uniques `<branche>-<build>` |
| Pods backend redémarrés au 1er lancement K8s | MySQL pas encore prêt | initContainer `wait-for-mysql` |
| 502 pendant un rolling update | trafic envoyé à un pod en arrêt | `preStop: sleep 10` |
| Certificat ngrok émis par Fortinet | inspection TLS du réseau local | sans impact sur GitHub (webhook reçu depuis Internet) |

---

## 👤 Auteur

**Meryam Chouaiti** — 3ACC2, ESPRIT
Code source de l'application fourni par l'équipe pédagogique ESPRIT (UP ASI).
