# devops-capstone-project

![Build Status](https://github.com/atharvpatil18/devops-capstone-project/actions/workflows/ci-build.yaml/badge.svg)

## Project Overview
`devops-capstone-project` is a RESTful Customer Accounts microservice built with Python Flask and SQLAlchemy for an e-commerce platform. It supports creating, reading, updating, deleting, and listing customer accounts, developed using Agile planning, Test Driven Development (TDD), GitHub Actions CI, Flask-Talisman and Flask-CORS security, Docker containerization, and Kubernetes/OpenShift deployment.

## API Endpoints
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Health check endpoint |
| `POST` | `/accounts` | Create a new customer account |
| `GET` | `/accounts` | List all customer accounts |
| `GET` | `/accounts/<id>` | Read a single customer account |
| `PUT` | `/accounts/<id>` | Update an existing customer account |
| `DELETE` | `/accounts/<id>` | Delete a customer account |
