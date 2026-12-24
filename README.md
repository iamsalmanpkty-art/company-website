# Automated CI/CD Pipeline Using Jenkins (Separate Build & Deployment Servers)

**Zoople Technologies – DevOps Practical Project 02**  
**Author:** Muhammed Salman (`iamsalmanpkty-art`)

## Overview
This project implements an automated CI/CD pipeline using **Jenkins**, **Docker**, **Docker Hub**, **GitHub**, and **Nginx** across three separate AWS EC2 Ubuntu servers:
1. **Jenkins Server (Controller)** – Manages the pipeline, credentials, and dispatches jobs.
2. **Build Server (`build-server` agent)** – Checks out code from GitHub, builds the Docker image, and pushes it to Docker Hub.
3. **Deployment Server (`deploy-server` agent)** – Pulls the latest image from Docker Hub, replaces the old container, and serves the website on port `9090:80`.

## Project Structure
```text
company-website/
├── index.html      # Static Company Landing Page (HTML5)
├── style.css       # Responsive stylesheet (CSS3)
├── Dockerfile      # Builds lightweight Nginx image serving the site on port 80
├── Jenkinsfile     # Declarative pipeline using build-server and deploy-server agents
└── README.md       # Project documentation
