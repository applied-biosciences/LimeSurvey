---
title: "AWS ECS & ECR Deployment"
wiki_page_id: "page-aws-deploy"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [deploy/ecs-task-definition.json](deploy/ecs-task-definition.json)
- [CALMOS-DEPLOYMENT.md](CALMOS-DEPLOYMENT.md)
- [editor/README.md](editor/README.md)
- [package.json](package.json)
- [rsbuild.config.js](rsbuild.config.js)
</details>

# AWS ECS & ECR Deployment

Deployment of the LimeSurvey application to AWS involves a containerized workflow using Amazon Elastic Container Service (ECS) and Amazon Elastic Container Registry (ECR). The system packages the PHP backend and the compiled React Editor SPA into a single Docker image for scalable hosting.

Sources: [CALMOS-DEPLOYMENT.md](CALMOS-DEPLOYMENT.md), [editor/README.md](editor/README.md)

## Deployment Architecture

The architecture utilizes ECS Task Definitions to manage container execution parameters and resource allocation.

### Infrastructure Components

| Component | Function |
| :--- | :--- |
| **ECR Repository** | Stores the versioned Docker images for LimeSurvey. |
| **ECS Cluster** | Provides the compute resources (Fargate or EC2) to run the application. |
| **ECS Task Definition** | Defines the container image, CPU, memory, and environment variables. |
| **ECS Service** | Maintains the desired number of running task instances. |

Sources: [deploy/ecs-task-definition.json](deploy/ecs-task-definition.json), [CALMOS-DEPLOYMENT.md](CALMOS-DEPLOYMENT.md)

### Deployment Data Flow

The following diagram illustrates the workflow from local development to the AWS cloud environment:

```mermaid
flowchart TD
    A[Local Developer] -->|Build SPA| B[editor/build/]
    B -->|Docker Build| C[Docker Image]
    C -->|Authenticate| D[AWS ECR]
    D -->|Push Image| E[ECR Registry]
    E -->|Update Task| F[ECS Task Definition]
    F -->|Service Update| G[ECS Service]
    G -->|Spawn Containers| H[LimeSurvey Instance]
```

This flow ensures that the frontend assets are bundled within the application container before it is registered in the cloud registry.
Sources: [CALMOS-DEPLOYMENT.md](CALMOS-DEPLOYMENT.md), [editor/README.md:95-105](editor/README.md#L95-L105)

## Build Process

Before deployment, you must build the frontend SPA assets to ensure they are available for the PHP backend to serve.

1.  Navigate to the `editor/` directory.
2.  Install dependencies using `npm install`.
3.  Run `npm run build` to generate the production bundle in `editor/build/`.
4.  The `postbuild.js` script automatically generates the translation manifest and copies assets.

The ReactEditor plugin in the PHP backend serves these built files directly in production.
Sources: [editor/README.md:75-90](editor/README.md#L75-L90), [package.json](package.json)

## ECS Task Configuration

The task definition specifies the container runtime environment. It maps host resources to the containerized LimeSurvey application.

### Resource Allocation
The task definition typically configures the following resource limits:
- **CPU**: Allocated units (e.g., 512).
- **Memory**: Hard or soft limits (e.g., 1024 MB).
- **Network Mode**: Usually set to `awsvpc` for Fargate compatibility.

Sources: [deploy/ecs-task-definition.json](deploy/ecs-task-definition.json)

### Container Environment
The container definition includes port mappings for HTTP traffic and environment variables for database connectivity.

| Variable | Description |
| :--- | :--- |
| `DB_HOST` | Endpoint for the RDS or external database. |
| `DB_USER` | Database username. |
| `DB_PASSWORD` | Database password (typically injected via AWS Secrets Manager). |
| `DB_NAME` | The specific database schema for LimeSurvey. |

Sources: [deploy/ecs-task-definition.json](deploy/ecs-task-definition.json), [CALMOS-DEPLOYMENT.md](CALMOS-DEPLOYMENT.md)

## Automation and Scripting

The project uses a deployment script (often `deploy.sh`) to automate interaction with the AWS CLI.

### Automated Steps
1.  **Authentication**: You login to ECR using the `aws ecr get-login-password` command.
2.  **Tagging**: You tag the local Docker image with the ECR repository URI and a version tag (e.g., `latest` or a commit hash).
3.  **Pushing**: You push the image to the remote registry.
4.  **Registration**: You register a new revision of the ECS Task Definition with the updated image URI.
5.  **Service Update**: You force a new deployment on the ECS Service to pull the latest image.

Sources: [CALMOS-DEPLOYMENT.md](CALMOS-DEPLOYMENT.md)

## Conclusion

AWS ECS and ECR deployment provides a robust pipeline for LimeSurvey. By separating the SPA build from the container orchestration, the project maintains a clear distinction between frontend asset preparation and infrastructure management. This approach supports scalable survey hosting with consistent environment configurations.
