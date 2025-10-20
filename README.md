# Task 4 - CI/CD Pipeline

This repository contains the CI/CD pipeline for the Kaiburr 2025 assessment.  
The pipeline builds and Dockerizes both the **Task 1 backend** and **Task 3 frontend**.

---

## 🔧 Pipeline Overview

- Build backend (Java Spring Boot) with Maven
- Build frontend (React + TypeScript) with npm
- Dockerize both backend and frontend
- Push Docker images to Docker Hub

---

## 📸 Screenshots

### backend-docker-build
![backend-docker-build](https://github.com/Varshith34/KaiburrTask4/blob/032d9b6b6ce6faa66979e2fe4dc622b1cd708f73/screenshots/Backend1.png)


### backend-pipeline
![backend-pipeline](https://github.com/Varshith34/KaiburrTask4/blob/032d9b6b6ce6faa66979e2fe4dc622b1cd708f73/screenshots/Frontend.png)


### frontend-docker-build
![frontend-docker-build](https://github.com/Varshith34/KaiburrTask4/blob/032d9b6b6ce6faa66979e2fe4dc622b1cd708f73/screenshots/Frontend.png)



---

## 📝 Instructions

1. Clone your backend and frontend repositories locally.
2. Make sure your GitHub secrets are set:
   - `DOCKER_USERNAME`
   - `DOCKER_PASSWORD`
3. Push any changes to `main` branch.
4. Check GitHub Actions tab for pipeline execution.

---

## P Varshith Naga


