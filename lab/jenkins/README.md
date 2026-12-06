# Jenkins lab

Local Jenkins running in Docker for the CP1 exercises, so nothing gets installed on the host.

The image extends the official `jenkins/jenkins:lts-jdk21` with:

- Python 3 virtualenv with `pytest` and `flask` (on the `PATH`)
- WireMock standalone jar (path in `$WIREMOCK_JAR`)

## Usage

```bash
# Build and start
docker compose up -d --build

# Initial admin password for the setup wizard
docker compose exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword

# Shell inside the container
docker compose exec jenkins bash

# Stop (data is kept)
docker compose down

# Stop and wipe everything (jobs, plugins, config)
docker compose down -v
```

| Service | URL |
| ------- | --- |
| Jenkins | http://localhost:8080 |
| Flask (manual runs only) | http://localhost:5050 |
| WireMock (manual runs only) | http://localhost:9090 |

Flask is published on `5050` because macOS uses port `5000` for AirPlay Receiver.
