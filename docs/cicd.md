# GitHub Actions CI/CD Pipeline

## Workflow Configuration

- Workflow file: .github/workflows/ci.yml
- Branch: backstage-integration
- Runner: Self-hosted Linux X64
- Deployment platform: AWS EC2
- Container runtime: Docker
- Concurrency control: Enabled

## Pipeline Stages

1. Checkout source code
2. Generate unique Docker image tag
3. Build backend Docker image
4. Build frontend Docker image
5. Create Docker network if not available
6. Stop existing containers
7. Remove existing containers
8. Deploy backend container
9. Deploy frontend container
10. Verify application connectivity

## Docker Image Versioning

Docker image tags are generated dynamically using:

- Build date
- Git commit ID
- Workflow run number
- Workflow run attempt

## Deployment Environment

The pipeline is configured to execute on a self-hosted
GitHub Actions runner installed on AWS EC2.

Each successful deployment replaces the existing
frontend and backend containers with newly built images.

## Application URL

http://98.95.98.167:8080/
