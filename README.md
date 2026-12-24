<div align="center">

#  Automated CI/CD Pipeline Using Jenkins
### Separate Build & Deployment Servers on AWS EC2

<p>
  <img src="https://img.shields.io/badge/AWS-EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS EC2"/>
  <img src="https://img.shields.io/badge/Ubuntu-Linux-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu"/>
  <img src="https://img.shields.io/badge/Java-21-007396?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21"/>
  <img src="https://img.shields.io/badge/Jenkins-2.580.3-D24939?style=for-the-badge&logo=jenkins&logoColor=white" alt="Jenkins"/>
  <img src="https://img.shields.io/badge/Docker-Container-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Nginx-Alpine-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="Nginx"/>
</p>

<p>
  <b>Zoople Technologies – DevOps Practical Project 02</b><br/>
  Built &amp; Documented by <b>Muhammed Salman</b>
</p>

</div>

---

##  Project Overview
This project implements an end-to-end, **automated CI/CD pipeline** for a static Company Landing Page (<b>NovaCloud Solutions</b>) using **Jenkins** across **three separate AWS EC2 Ubuntu servers**.

Whenever code changes are committed to GitHub, Jenkins orchestrates a two-agent declarative pipeline:
- The **Build Server** checks out the code, builds the Docker image on `nginx:alpine`, and pushes versioned images to Docker Hub.
- The **Deployment Server** pulls the latest image from Docker Hub, replaces the old container, runs Nginx on port `9090:80`, and verifies the live website with `curl`.

---

##  Three-Server Architecture

```text
GitHub (main) ──► Jenkins Controller (jenkins-server :8080)
                        │
                        ├──► Build Agent (build-server)
                        │      • Checkout from GitHub
                        │      • docker build (:BUILD_NUMBER & :latest)
                        │      • docker login (Jenkins Credentials)
                        │      • docker push ──► Docker Hub
                        │
                        └──► Deploy Agent (deploy-server)
                               • docker pull (:latest)
                               • Stop & remove old container
                               • docker run -p 9090:80
                               • Verify with docker ps & curl (:9090)
