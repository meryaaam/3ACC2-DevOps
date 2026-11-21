pipeline {
    agent any

    tools {
        jdk   'JDK21'
        maven 'M3'
    }

    parameters {
        string(name: 'DOCKERHUB_USER', defaultValue: 'meryaaaaam', description: 'Docker Hub username (image namespace)')
        booleanParam(name: 'PUSH_TO_DOCKERHUB', defaultValue: true, description: 'Push images to Docker Hub (needs the dockerhub-creds credential)')
    }

    environment {
        // Image naming rule: [nomprenom][classe][nomProjet]
        IMAGE_BASE     = 'meryamchouaiti3acc2gestionprojets'
        DH_USER        = "${params.DOCKERHUB_USER ?: 'meryaaaaam'}"
        BACKEND_IMAGE  = "${DH_USER}/${IMAGE_BASE}-backend"
        FRONTEND_IMAGE = "${DH_USER}/${IMAGE_BASE}-frontend"
        IMAGE_TAG      = "${BUILD_NUMBER}"
        // Tests need MySQL: Jenkins sits on the app network, so "mysql" resolves
        SPRING_DATASOURCE_URL = 'jdbc:mysql://mysql:3306/test_db?createDatabaseIfNotExist=true'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'git log -1 --oneline'
            }
        }

        stage('Build') {
            steps {
                dir('backend') {
                    sh 'mvn -B clean compile'
                }
            }
        }

        stage('Test') {
            steps {
                dir('backend') {
                    // verify = test + JaCoCo coverage report + jar
                    sh 'mvn -B verify'
                }
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml'
                    archiveArtifacts artifacts: 'backend/target/*.jar', allowEmptyArchive: true, fingerprint: true
                }
            }
        }

        stage('SonarQube') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        // qualitygate.wait: fail the build if the Quality Gate fails (no webhook needed)
                        sh 'mvn -B sonar:sonar -Dsonar.host.url=$SONAR_HOST_URL -Dsonar.token=$SONAR_AUTH_TOKEN -Dsonar.qualitygate.wait=true'
                    }
                }
            }
        }

        stage('Docker build') {
            steps {
                sh '''
                    docker build -t $BACKEND_IMAGE:$IMAGE_TAG  -t $BACKEND_IMAGE:latest  backend
                    docker build -t $FRONTEND_IMAGE:$IMAGE_TAG -t $FRONTEND_IMAGE:latest frontend
                    docker images | grep $IMAGE_BASE
                '''
            }
        }

        stage('Push to DockerHub') {
            when { expression { params.PUSH_TO_DOCKERHUB } }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'DOCKER_USER',
                                                  passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push $BACKEND_IMAGE:$IMAGE_TAG
                        docker push $BACKEND_IMAGE:latest
                        docker push $FRONTEND_IMAGE:$IMAGE_TAG
                        docker push $FRONTEND_IMAGE:latest
                    '''
                }
            }
            post {
                always { sh 'docker logout || true' }
            }
        }

        stage('Deploy') {
            steps {
                // Uses the images built above (BACKEND_IMAGE / FRONTEND_IMAGE / IMAGE_TAG).
                // Only the app services: prometheus/grafana bind-mount config files by
                // host path, which does not exist inside the Jenkins workspace.
                sh 'docker compose -f docker-compose.yml up -d --no-build mysql backend frontend'
                // Smoke test through the app network
                sh '''
                    for i in $(seq 1 30); do
                        if curl -fs http://backend:8080/entreprise/all > /dev/null; then
                            echo "Backend is up"; exit 0
                        fi
                        sleep 3
                    done
                    echo "Backend did not answer"; docker logs --tail 50 gp-backend; exit 1
                '''
                sh 'curl -fs -o /dev/null http://frontend:80/ && echo "Frontend is up"'
            }
        }
    }

    post {
        success { echo "Deployed ${BACKEND_IMAGE}:${IMAGE_TAG} and ${FRONTEND_IMAGE}:${IMAGE_TAG}" }
        failure { echo 'Pipeline failed - check the stage logs above.' }
        always  { sh 'docker image prune -f || true' }
    }
}
