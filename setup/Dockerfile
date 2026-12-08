# Base image: Jenkins LTS on Java 21
FROM jenkins/jenkins:lts-jdk21

# Switch to root user for installations
USER root

# Update and install prerequisites
# lsb-release is needed for $(lsb_release -cs) below
RUN apt-get update && apt-get install -y \
    apt-transport-https ca-certificates curl gnupg lsb-release

# Add Docker's official GPG key
RUN install -m 0755 -d /etc/apt/keyrings \
 && curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg \
 && chmod a+r /etc/apt/keyrings/docker.gpg

# Set up the Docker stable repository
# If this fails for trixie, replace $(lsb_release -cs) with bookworm
RUN echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian $(lsb_release -cs) stable" \
    > /etc/apt/sources.list.d/docker.list

# Update apt package index again and install Docker CLI and the Compose v2 plugin
# Clean the apt cache afterwards to keep the image small
RUN apt-get update && apt-get install -y docker-ce-cli docker-compose-plugin \
 && rm -rf /var/lib/apt/lists/*

# Switch back to jenkins user
USER jenkins

# Install Jenkins plugins (both in one command so dependencies resolve together)
RUN jenkins-plugin-cli --plugins blueocean json-path-api:2.9.0-148.v22a_7ffe323ce
