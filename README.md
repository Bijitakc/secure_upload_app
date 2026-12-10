# Secure Upload App

A secure file upload service built with Flask and AWS S3. The application uses pre-signed URLs for direct client-to-S3 uploads and downloads, while Flask handles authorization, metadata, and file validation. 

Designed with security-conscious file handling in mind, with potential applications in healthcare, fintech, legal, and HR workflows.

**Implementation article:** https://medium.com/@bijitakc/how-i-built-a-secure-file-upload-service-with-flask-docker-and-aws-s3-56dc7420ae76

## Features

- Flask REST API
- Direct client-to-S3 uploads/downloads using pre-signed URLs
- S3 server-side encryption
- PostgreSQL
- Docker & Docker Compose
- Kubernetes deployment
- Kubernetes Ingress with TLS
- Resource requests/limits
- Horizontal Pod Autoscaler
- Persistent PostgreSQL storage
- Terraform-managed AWS infrastructure
- LocalStack for local AWS infrastructure development
- GitHub Actions CI
- Docker images published to GitHub Container Registry

## Docker

### Environment
Copy `.env.sample` to `.env.dev` and add the required variables.

### Run the project using Docker by following these steps

- `docker compose --env-file .env.dev -f docker-compose-dev.yml build`
- `docker compose --env-file .env.dev -f docker-compose-dev.yml up -d`

### Initial steps to set up DB

- `docker exec -it main-app sh`
- `python manage.py create_db`
- `flask db stamp head`
- `flask db upgrade`

## Testing

The project uses pytest for automated route tests. Tests run inside a dedicated Docker Compose service, keeping the test environment separate from the development application.

### Run tests
`docker compose -f docker-compose-dev.yml run --rm test`


### Test environment
The test service:
- Uses a dedicated Docker build stage with test dependencies.
- Loads test-specific configuration from .env.test.
- Uses an isolated SQLite database for tests.
- Uses pytest fixtures for application setup, test client creation, and database cleanup.

Create .env.test in the project root with the required test configuration. See .env.test.sample for the expected variables.

Tests can be run independently without starting the application stack.


## Kubernetes

Kubernetes manifests are available in the `k8s/` directory.

### Deploy locally using Minikube

- `minikube start`
- `kubectl apply -f k8s/`

### Check the deployment

- `kubectl get pods`
- `kubectl get services`
- `kubectl get ingress`
- `kubectl get hpa`

The application is exposed locally through:

`https://upload.local`

The local TLS certificate and private key are intentionally excluded from Git.

**Kubernetes Implementation Article:** https://medium.com/@bijitakc/i-added-kubernetes-to-my-flask-app-heres-what-i-learned-81b1ef4d2341

## Infrastructure as Code

Terraform configuration is available in the `terraform/` directory.

It provisions the AWS infrastructure for the application, including:
- **S3:** Bucket with server-side encryption, public access blocks, HTTPS-only bucket policy, and CORS configuration.
- **IAM:** EC2 instance role with a least-privilege S3 access policy, IAM instance profile, and AWS Systems Manager permissions.
- **Networking:** Custom VPC, public and private subnets, Internet Gateway, route tables, and security groups.
- **Compute:** EC2 instance configured with an Ubuntu AMI, Docker installation through user data, and an Elastic IP.

The Terraform configuration is set up to work with both AWS and LocalStack, allowing infrastructure development and testing locally without requiring a real AWS account. LocalStack was used to test the Terraform workflow and resource provisioning.

**Terraform Implementation Article:** https://medium.com/@bijitakc/i-added-terraform-to-my-flask-app-heres-what-i-learned-234618c09af4

## CI

GitHub Actions runs the CI pipeline on pull requests targeting `master` and pushes to `master`.

The pipeline performs:

- Python code linting with Ruff.
- Dependency vulnerability auditing with `pip-audit`.
- Automated testing with pytest.
- Docker image building.
- Container vulnerability scanning with Trivy.

On pushes to `master`, validated Docker images are published to GitHub Container Registry (GHCR).

Images are tagged with:

- `latest`
- `<git-commit-sha>`

## Monitoring
The application is instrumented with Prometheus metrics and monitored using Prometheus and Grafana.

### Monitoring Stack
- **Prometheus** — collects and stores application and Kubernetes metrics
- **Prometheus Operator / ServiceMonitor** — discovers the Flask application and configures metric scraping
- **prometheus-flask-exporter** — exposes Flask HTTP request metrics at `/metrics`
- **Grafana** — visualizes application metrics through a dashboard

### Monitoring Flow

```text
Flask Application
       │
       │ /metrics
       ▼
ServiceMonitor
       │
       ▼
Prometheus
       │
       │ PromQL
       ▼
Grafana Dashboard
```

### Grafana Dashboard

![Grafana Dashboard](docs/grafana-dashboard.png)

The dashboard currently tracks:

- Request rate
- 5xx error rate
- P95 request latency
