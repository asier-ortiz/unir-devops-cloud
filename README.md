# unir-devops-cloud

[![UNIR](https://img.shields.io/badge/UNIR-DevOps%20%26%20Cloud-0098CD?style=flat-square)](https://www.unir.net/ingenieria/curso-devops-cloud-computing-produccion-software/)
![Status](https://img.shields.io/badge/status-in%20progress-yellow?style=flat-square)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-FE5196?style=flat-square&logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org/en/v1.0.0/)
![Last commit](https://img.shields.io/github/last-commit/asier-ortiz/unir-devops-cloud?style=flat-square)

Exercises from UNIR's DevOps & Cloud program: Git, Jenkins, Docker, Kubernetes, Terraform, Ansible, AWS & Azure.

Exercises completed as part of [UNIR's Advanced Program in DevOps & Cloud](https://www.unir.net/ingenieria/curso-devops-cloud-computing-produccion-software/).

## Program

| Module | Topics |
| ------ | ------ |
| 1. Introduction to DevOps | DevOps origins, agile & release management, team organization |
| 2. Continuous Integration & software quality | CI, SemVer, GitOps, testing, deployment strategies, continuous delivery |
| 3. Cloud environments in DevOps | Cloud, IaC with Terraform, containers & orchestration, CMDB, Ansible + AWX |
| 4. Monitoring, dashboards & DevSecOps | DevOps metrics, dashboards, secrets & vulnerability management, DevSecOps |

## Exercises

Some exercises require their own repository (Jenkins pipelines bound to specific branches such as `master`, `develop` or `feature_*`), so this repository acts as the index for all of them.

| Exercise | Description | Repository | Status |
| -------- | ----------- | ---------- | ------ |
| CP1 · Optional 1 | Jenkins CI pipeline, distributed agents, new microservices, pipeline reliability | [unir-cp1-optional1](https://github.com/asier-ortiz/unir-cp1-optional1) | 🚧 |
| CP1 · A | Full CI pipeline: unit, integration, coverage, static analysis, security & performance tests | — | 🔜 |
| CP1 · Optional 2 | AWS infrastructure and serverless stack for a To-Do REST API | — | 🔜 |
| CP1 · B | Full CI/CD on AWS with SAM, Lambda, API Gateway & DynamoDB | — | 🔜 |

## Local lab

Docker setups to run the exercise tooling locally without installing it on the host.

| Lab | Description |
| --- | ----------- |
| [Jenkins](lab/jenkins) | Jenkins LTS controller with Python (pytest, flask) and WireMock |

## Tech stack

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Podman](https://img.shields.io/badge/Podman-892CA0?style=flat-square&logo=podman&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![OpenShift](https://img.shields.io/badge/OpenShift-EE0000?style=flat-square&logo=redhatopenshift&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Vagrant](https://img.shields.io/badge/Vagrant-1868F2?style=flat-square&logo=vagrant&logoColor=white)
![Packer](https://img.shields.io/badge/Packer-02A8EF?style=flat-square&logo=packer&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square)

> Course material (theory and assignment statements) is copyrighted by UNIR and is intentionally not included in this repository.

## Author

**Asier Ortiz García** — Full-stack & Data developer.
