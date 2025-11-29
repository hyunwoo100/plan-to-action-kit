# Plan to Action Kit

> **Plan to Action: Infrastructure as Code for Developers.**
>
> 본 리포지토리는 개발자를 위한 **실행 가능한 인프라 아키텍처(Actionable Architecture)** 예제 라이브러리입니다.
> Docker Compose를 기반으로 하며, 단 한 줄의 명령어로 엔터프라이즈급 개발 환경을 프로비저닝(Provisioning)하는 것을 목표로 합니다.

## Prerequisites

다음 도구의 설치가 선행되어야 합니다.

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Required)
- [Git](https://git-scm.com/) (Required)

## 🗺️ Architecture Roadmap

| Episode | Topic | Stack | Status |
|:---:|:---|:---|:---:|
| **Ep.0** | **Environment Setup** | Docker, Git | ✅ Ready |
| **Ep.1** | **Data Persistence** | PostgreSQL, pgAdmin | 🚧 In Progress |

## Quick Start

각 챕터 디렉토리 내에서 `docker-compose`를 실행하여 인프라를 기동합니다.

```bash
# Example: Deploying Database Layer
cd 01-database
docker-compose up -d
```
