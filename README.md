# Dockerized Flask Application on AWS EC2

## Project Overview

This project demonstrates how to containerize a Python Flask application using Docker and deploy it on an AWS EC2 instance.

## Technologies Used

- Python
- Flask
- Docker
- AWS EC2
- Amazon Linux 2023
- Git & GitHub

## Project Structure

```
docker-flask-app/
├── app.py
├── Dockerfile
├── requirements.txt
└── README.md
```

## Build Docker Image

```bash
docker build -t flask-app .
```

## Run Docker Container

```bash
docker run -d -p 5000:5000 --name flask-container flask-app
```

## Verify Running Container

```bash
docker ps
```

## Application Output

Open:

```
http://<EC2-Public-IP>:5000
```

Example:

```
Hello from Docker on AWS EC2!
```

## Learning Outcomes

- Docker image creation
- Docker container deployment
- Flask application containerization
- AWS EC2 deployment
- GitHub version control
