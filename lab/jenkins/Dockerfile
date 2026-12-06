# Jenkins controller for the CP1 exercises.
# Official LTS image (Debian + JDK 21) plus the tools the pipeline calls:
# Python with pytest/flask and the WireMock standalone jar.
FROM jenkins/jenkins:lts-jdk21

USER root

# Debian blocks system-wide pip installs (PEP 668), so I keep the Python
# tooling in its own virtualenv and put it first on the PATH. Jenkins inherits
# this PATH, so `pytest` and `flask` work straight from the `sh` steps.
RUN apt-get update \
    && apt-get install -y --no-install-recommends python3 python3-venv \
    && rm -rf /var/lib/apt/lists/*

ENV VIRTUAL_ENV=/opt/venv
ENV PATH="${VIRTUAL_ENV}/bin:${PATH}"
RUN python3 -m venv "${VIRTUAL_ENV}" \
    && pip install --no-cache-dir pytest flask

# WireMock to mock the sqrt service. The class uses the old Java 8 build (2.x);
# 3.x is the current stable line and runs fine on JDK 21.
# ADD from a URL saves the file as 600, hence the chmod so the jenkins user can read it.
# The folder is created first: otherwise ADD creates it with that same 644 mode
# and nobody but root can get into it.
ARG WIREMOCK_VERSION=3.13.2
RUN mkdir -p /opt/wiremock
ADD --chmod=644 \
    https://repo1.maven.org/maven2/org/wiremock/wiremock-standalone/${WIREMOCK_VERSION}/wiremock-standalone-${WIREMOCK_VERSION}.jar \
    /opt/wiremock/wiremock-standalone.jar
ENV WIREMOCK_JAR=/opt/wiremock/wiremock-standalone.jar

# Back to the unprivileged user the official image runs Jenkins with.
USER jenkins
