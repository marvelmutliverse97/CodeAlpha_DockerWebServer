# CodeAlpha - Docker Web Server

## Project Overview
This project demonstrates how to containerize and deploy a custom web server using Docker, Nginx, GitHub Actions, and Microsoft Azure.

Developed as part of the CodeAlpha DevOps Internship.

## Technologies Used
- HTML
- CSS
- Docker
- Nginx
- GitHub Actions
- Azure Container Instances
- GitHub Container Registry

## Features
- Custom responsive webpage
- Dockerized Nginx web server
- Automated Docker image build
- Automated container testing
- Docker image publishing
- Deployment to Microsoft Azure

## Project Files
- index.html - Custom webpage
- Dockerfile - Docker image configuration
- .github/workflows/docker-build.yml - Build and test automation
- .github/workflows/publish.yml - Image publishing automation

## How to Run Locally

Requirements:
- Docker installed and running

Build the image:

docker build -t codealpha-webserver .

Run the container:

docker run -d -p 8080:80 --name codealpha-webserver codealpha-webserver

Open:

http://localhost:8080

Stop the container:

docker stop codealpha-webserver

## Azure Deployment
The Docker image was published to GitHub Container Registry and deployed using Azure Container Instances.

Region: Japan East

The deployment was verified by accessing the website and receiving HTTP 200 OK.

Note: The Azure container may be deleted after testing to avoid ongoing charges.

## Results
- Docker image built successfully
- GitHub Actions workflow completed
- Container deployed successfully
- Custom website accessible in browser

## Developer
Bindu Narayani

CodeAlpha DevOps Internship
