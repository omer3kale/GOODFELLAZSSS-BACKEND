# GOODFELLAZSSS-BACKEND

Spring Boot backend for MCFootball — fetches live match data, validates it
against the FootballSite DSL using MontiCore CoCos, and writes `.fb` model files.

## Architecture

```
GOODFELLAZSSS (monorepo)          GOODFELLAZSSS-BACKEND (this repo)
├── FootballSite.mc4 grammar      ├── Spring Boot 2.7.18
├── MontiCore generator           ├── API client (API-Football)
├── CoCo validators               ├── Model validator (uses generator)
├── Static HTML site              └── .fb model writer
└── publishes: mcfootball-generator:1.0.0
         ↓
    consumed via Maven dependency
```

## Prerequisites

- JDK 11
- Gradle 7.6.4 (wrapper included)
- `mcfootball-generator` published to mavenLocal or GitHub Packages

## Build

```bash
./gradlew clean bootJar
```

## Run

```bash
java -jar build/libs/mcfootball-backend-1.0.0.jar
# or
./gradlew bootRun
```

## Docker

```bash
docker build -t mcfootball-backend .
docker run --rm -p 8080:8080 mcfootball-backend
```

## API

- `GET /actuator/health` — health check
- `POST /api/refresh` — trigger data refresh for configured leagues

## Target Domain

`https://api.goodfellazsss.io` (DNS + hosting TBD)
