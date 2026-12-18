# GitHub Actions CI/CD Pipeline

## Workflow Configuration

- Workflow file: .github/workflows/ci.yml
- Branch: backstage-integration
- Runner: GitHub-hosted Ubuntu

## Pipeline Stages

1. Checkout source code
2. Generate unique Docker image tag
3. Build backend Docker image
4. Build frontend Docker image
5. Create Docker network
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

The pipeline performs a temporary test deployment
on the GitHub-hosted runner.

The existing AWS EC2 deployment remains unaffected.
