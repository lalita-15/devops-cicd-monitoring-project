# DevOps CI/CD Pipeline Project


## Overview

This project demonstrates an end-to-end DevOps workflow for building, deploying, and monitoring a portfolio website using DevOps tools and practices.

The project integrates CI/CD pipeline automation to streamline application deployment, Docker for containerization, and monitoring to observe application and deployment health. It demonstrates how automation, containerization, deployment, and monitoring work together to improve deployment reliability, visibility, and operational management.

The goal of this project is to minimize manual deployment effort, automate application delivery, and monitor the deployed application as part of a practical DevOps workflow.
---
##Project Architecture##

                   DEVELOPER
                       │
                  writes code
                       │
                       ▼
                    VS CODE
                       │
                    git push
                       │
                       ▼
                    GITHUB
                       │
                 Jenkins polls
                 every 5 min
                       │
                       ▼
                   JENKINS
              (runs on Windows)
                       │
            ┌──────────────────┐
            │   Jenkinsfile    │
            │                  │
            │ 1. Build image   │
            │ 2. Tag image     │
            │ 3. Login Hub     │
            │ 4. Push image    │
            │ 5. Cleanup       │
            └────────┬─────────┘
                     │
                     ▼
               DOCKER HUB
          lalita15/devops-cicd-project
               v1, v2, latest
                     │
                     │ image stored here
                     │
                     ▼
              WSL2 - UBUNTU
                     │
              ┌──────────────┐
              │    ANSIBLE   │
              │  Playbook    │
              │  runs these: │
              │ kubectl apply│
              └──────┬───────┘
                     │
                     ▼
            KUBERNETES (Kind)
          ┌────────────────────┐
          │                    │
          │  ┌───┐ ┌───┐ ┌───┐│
          │  │Pod│ │Pod│ │Pod││  ← 3 replicas
          │  │ 1 │ │ 2 │ │ 3 ││
          │  └───┘ └───┘ └───┘│
          │                    │
          │  if pod crashes →  │
          │  auto restart ♻️   │
          │                    │
          │  NodePort: 30080   │
          └────────┬───────────┘
                   │
                   │ port-forward
                   │
          ┌────────▼───────────┐
          │    MONITORING      │
          │                    │
          │  PROMETHEUS        │
          │  collects metrics  │
          │  CPU, RAM, Network │
          │        │           │
          │        ▼           │
          │  GRAFANA           │
          │  shows dashboard   │
          │  real time graphs  │
          └────────────────────┘
                   │
                   ▼
            BROWSER ACCESS
          localhost:8888  → Website
          localhost:9090  → Prometheus
          localhost:3000  → Grafana

## What I did step by step

**Step 1 - Built the Website**
- Made a portfolio website using HTML, CSS and JavaScript
- Tested it locally in VS Code

**Step 2 - Pushed to GitHub**
- Created a Git repository
- Pushed all code to GitHub

**Step 3 - Dockerized the App**
- Wrote a Dockerfile
- Built a Docker image
- Ran a container to test the website was working

**Step 4 - Set up Jenkins Pipeline**
- Wrote a Jenkinsfile with pipeline stages
- Connected Jenkins to GitHub using SCM polling
- Jenkins now automatically builds the Docker image when code is pushed

**Step 5 - Connected Docker Hub**
- Created a Docker Hub account
- Generated a Personal Access Token for secure login
- Added credentials in Jenkins
- Jenkins pushes the image to Docker Hub after every build
- Images are versioned as v1, v2, v3 and latest

**Step 6 - Fixed Issues**
- Docker login was failing with password so switched to Access Token
- Fixed bat vs sh commands in Jenkinsfile for Windows Jenkins
- Debugged using Jenkins Console Output

**Step 7 - Deployed on Kubernetes**
- Set up a local Kubernetes cluster using Kind
- Wrote deployment.yml to pull image from Docker Hub and run 3 pods
- Wrote service.yml to expose the app on port 30080
- If one pod crashes, Kubernetes automatically restarts it

**Step 8 - Automated with Ansible**
- Wrote an Ansible playbook
- Instead of running kubectl commands manually, just run one command and Ansible does everything automatically

**Step 9 - Set up Monitoring**
- Installed Helm (package manager for Kubernetes)
- Installed Prometheus using Helm to collect cluster metrics
- Installed Grafana using Helm to visualize the data
- Connected Prometheus as data source in Grafana
- Imported Kubernetes monitoring dashboard
- Can now see CPU usage, memory usage, network traffic in real time


## Technologies Used

- HTML, CSS, JavaScript
- Git and GitHub
- Jenkins
- Docker and Docker Hub
- Kubernetes (Kind)
- Ansible
- Helm
- Prometheus
- Grafana

