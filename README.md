# general-config

This repository contains the general-config multi-module Gradle project (backend, database, frontend).

Quick start

1) Start Postgres
   cd database
   docker-compose up -d

2) Start backend
   ./gradlew :backend:bootRun

3) Frontend
   cd frontend
   npm install
   npm start

Notes
- Backend connects to Postgres at jdbc:postgresql://db:5432/general_config (service name "db" in docker-compose).
- The frontend dev server uses proxy.conf.json to forward /api to http://localhost:8080 to avoid CORS.
