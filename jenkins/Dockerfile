# Jenkins LTS + Docker CLI/Compose + Maven, pre-configured with Configuration as Code
FROM jenkins/jenkins:lts-jdk21

USER root

# Docker CLI + compose/buildx plugins (talks to the host daemon through the mounted socket)
COPY --from=docker:cli /usr/local/bin/docker /usr/local/bin/docker
COPY --from=docker:cli /usr/local/libexec/docker/cli-plugins/ /usr/local/libexec/docker/cli-plugins/

# Maven 3.9.9 (registered as the "M3" tool in casc/jenkins.yaml)
COPY --from=maven:3.9.9-eclipse-temurin-17 /usr/share/maven /opt/maven

# The local repo is bind-mounted from Windows with a different owner; let git trust it
RUN git config --system --add safe.directory '*'

USER jenkins

# Plugins (versions resolved by the plugin manager)
COPY plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli --plugin-file /usr/share/jenkins/ref/plugins.txt

# Configuration as Code
COPY casc/ /var/jenkins_home/casc/
ENV CASC_JENKINS_CONFIG=/var/jenkins_home/casc/jenkins.yaml
