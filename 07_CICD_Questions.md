# CI/CD Interview Questions & Answers - Junior DevOps Engineer
## (Jenkins, GitHub Actions, GitLab CI/CD, AWS CodePipeline)

---

## SECTION 1: CI/CD FUNDAMENTALS

### Q1: What is CI/CD? Explain each stage.
**Answer:**

```
CI/CD Pipeline:

┌────────────┐   ┌────────────┐   ┌────────────┐   ┌────────────┐   ┌────────────┐
│   CODE      │──▶│   BUILD    │──▶│   TEST     │──▶│  DEPLOY    │──▶│  MONITOR   │
│             │   │            │   │            │   │  (Staging)  │   │            │
│ Git Push    │   │ Compile    │   │ Unit Tests │   │ Integration │   │ Prometheus │
│ PR Created  │   │ Docker     │   │ Integration│   │ Production  │   │ Grafana    │
│             │   │ Build      │   │ Security   │   │             │   │ Alerts     │
└────────────┘   └────────────┘   └────────────┘   └────────────┘   └────────────┘
```

**CI (Continuous Integration):**
- Developers merge code frequently (multiple times/day)
- Every merge triggers automated build and tests
- Catch bugs early, maintain code quality
- **Tools:** Jenkins, GitHub Actions, GitLab CI

**CD (Continuous Delivery):**
- Code is always in a deployable state
- Deployment to production requires **manual approval**
- Automated pipeline up to staging

**CD (Continuous Deployment):**
- Every change that passes tests is **automatically deployed** to production
- No manual intervention
- Requires high confidence in tests

```
Continuous Integration:   Code → Build → Test ✓
Continuous Delivery:      Code → Build → Test → [Manual Approval] → Deploy
Continuous Deployment:    Code → Build → Test → Deploy (automatic)
```

---

### Q2: What are the benefits of CI/CD?
**Answer:**
1. **Faster releases** — Automate repetitive tasks
2. **Early bug detection** — Tests run on every commit
3. **Reduced manual errors** — Automated, consistent process
4. **Faster feedback** — Developers know immediately if something broke
5. **Consistent deployments** — Same process every time
6. **Rollback capability** — Easy to revert to previous version
7. **Better collaboration** — Everyone integrates frequently
8. **Audit trail** — Every deployment is tracked

---

### Q3: What is the typical CI/CD pipeline for a web application?
**Answer:**
```yaml
Pipeline stages:

1. Source (Trigger):
   - Developer pushes code to Git
   - PR created or merged to main branch

2. Build:
   - Install dependencies (npm install, pip install)
   - Compile code (if needed)
   - Build Docker image
   - Push image to registry (ECR, Docker Hub)

3. Test:
   - Unit tests
   - Integration tests
   - Code linting / static analysis
   - Security scanning (SAST, dependency check)
   - Code coverage reports

4. Deploy to Staging:
   - Deploy to staging environment
   - Run smoke tests
   - Run E2E tests against staging

5. Approval (Continuous Delivery):
   - Manual review / approval gate
   - Or automatic (Continuous Deployment)

6. Deploy to Production:
   - Rolling update / Blue-Green / Canary
   - Database migrations
   - Health checks

7. Post-Deploy:
   - Verify health checks pass
   - Monitor error rates
   - Send notification (Slack, email)
   - Rollback if issues detected
```

---

## SECTION 2: JENKINS

### Q4: What is Jenkins and how does it work?
**Answer:**
Jenkins is an open-source **automation server** for CI/CD. It's the most widely used CI/CD tool.

**Key Concepts:**
| Concept | Description |
|---------|-------------|
| **Job/Project** | A single automated task |
| **Pipeline** | Multi-stage automated workflow |
| **Jenkinsfile** | Pipeline defined as code (in Git) |
| **Node/Agent** | Machine that executes jobs |
| **Master** | Central Jenkins server (orchestrates) |
| **Plugin** | Extension for additional functionality |
| **Workspace** | Directory where job runs |
| **Build** | Single execution of a job |

---

### Q5: Write a Jenkins Pipeline (Jenkinsfile).
**Answer:**

```groovy
// Jenkinsfile (Declarative Pipeline)
pipeline {
    agent any

    environment {
        DOCKER_REGISTRY = 'your-account.dkr.ecr.us-east-1.amazonaws.com'
        IMAGE_NAME = 'myapp'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo "Building branch: ${env.BRANCH_NAME}"
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Lint') {
            steps {
                sh 'npm run lint'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'
            }
            post {
                always {
                    junit 'test-results/*.xml'    // Publish test results
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh """
                    docker build -t ${DOCKER_REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} .
                    docker tag ${DOCKER_REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} \
                               ${DOCKER_REGISTRY}/${IMAGE_NAME}:latest
                """
            }
        }

        stage('Push to Registry') {
            steps {
                withCredentials([string(credentialsId: 'aws-ecr-token', variable: 'ECR_TOKEN')]) {
                    sh """
                        echo ${ECR_TOKEN} | docker login --username AWS --password-stdin ${DOCKER_REGISTRY}
                        docker push ${DOCKER_REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                        docker push ${DOCKER_REGISTRY}/${IMAGE_NAME}:latest
                    """
                }
            }
        }

        stage('Deploy to Staging') {
            steps {
                sh """
                    kubectl set image deployment/myapp \
                        myapp=${DOCKER_REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} \
                        -n staging
                    kubectl rollout status deployment/myapp -n staging --timeout=120s
                """
            }
        }

        stage('Deploy to Production') {
            when {
                branch 'main'    // Only deploy to prod from main branch
            }
            input {
                message "Deploy to Production?"
                ok "Yes, Deploy!"
            }
            steps {
                sh """
                    kubectl set image deployment/myapp \
                        myapp=${DOCKER_REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} \
                        -n production
                    kubectl rollout status deployment/myapp -n production --timeout=120s
                """
            }
        }
    }

    post {
        success {
            echo 'Pipeline succeeded!'
            // slackSend(message: "Build #${BUILD_NUMBER} succeeded!")
        }
        failure {
            echo 'Pipeline failed!'
            // slackSend(message: "Build #${BUILD_NUMBER} FAILED!", color: 'danger')
        }
        always {
            cleanWs()    // Clean workspace
        }
    }
}
```

---

### Q6: What is the difference between Declarative and Scripted Pipeline?
**Answer:**

| Feature | Declarative | Scripted |
|---------|------------|---------|
| **Syntax** | Structured, simpler | Groovy script, flexible |
| **Starts with** | `pipeline { }` | `node { }` |
| **Error handling** | Built-in `post` block | `try/catch/finally` |
| **Recommended** | ✅ Yes (best practice) | For complex logic |

```groovy
// Declarative (Recommended)
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh 'make build'
            }
        }
    }
}

// Scripted (More flexible)
node {
    stage('Build') {
        try {
            sh 'make build'
        } catch (e) {
            echo "Build failed: ${e}"
            throw e
        }
    }
}
```

---

### Q7: What are Jenkins Agents/Nodes?
**Answer:**
```
┌──────────────┐
│ Jenkins       │
│ Master        │  Orchestrates, schedules, stores config
│ (Controller)  │
└──────┬────────┘
       │
       ├───────────────┬──────────────┐
       ▼               ▼              ▼
┌──────────┐   ┌──────────┐   ┌──────────┐
│ Agent 1  │   │ Agent 2  │   │ Agent 3  │
│ (Linux)  │   │ (Docker) │   │ (K8s Pod)│
│ Runs jobs│   │ Runs jobs│   │ Runs jobs│
└──────────┘   └──────────┘   └──────────┘
```

**Agent Types:**
- **Permanent Agent** — Always-on server (EC2 instance)
- **Docker Agent** — Spin up container per build
- **Kubernetes Agent** — Pod per build (auto-scales)
- **Cloud Agent** — Spin up EC2 instance per build

```groovy
// Use Docker agent
pipeline {
    agent {
        docker {
            image 'node:18-alpine'
        }
    }
}

// Use Kubernetes pod as agent
pipeline {
    agent {
        kubernetes {
            yaml '''
            spec:
              containers:
              - name: node
                image: node:18
                command: ['cat']
                tty: true
            '''
        }
    }
}
```

---

## SECTION 3: GITHUB ACTIONS

### Q8: What is GitHub Actions? Write a workflow.
**Answer:**
GitHub Actions is a CI/CD platform built into GitHub. Workflows are defined in `.github/workflows/` as YAML files.

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  IMAGE_NAME: myapp
  AWS_REGION: us-east-1

jobs:
  # Job 1: Test
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run linter
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Upload test results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: coverage/

  # Job 2: Build and Push Docker Image
  build:
    needs: test                    # Runs after test job passes
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to Amazon ECR
        id: ecr-login
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build, tag, and push image
        env:
          ECR_REGISTRY: ${{ steps.ecr-login.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $ECR_REGISTRY/$IMAGE_NAME:$IMAGE_TAG .
          docker tag $ECR_REGISTRY/$IMAGE_NAME:$IMAGE_TAG $ECR_REGISTRY/$IMAGE_NAME:latest
          docker push $ECR_REGISTRY/$IMAGE_NAME:$IMAGE_TAG
          docker push $ECR_REGISTRY/$IMAGE_NAME:latest

  # Job 3: Deploy
  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment: production        # Requires approval

    steps:
      - name: Deploy to EKS
        run: |
          aws eks update-kubeconfig --name my-cluster --region ${{ env.AWS_REGION }}
          kubectl set image deployment/myapp myapp=$ECR_REGISTRY/$IMAGE_NAME:${{ github.sha }}
          kubectl rollout status deployment/myapp --timeout=120s
```

**Key GitHub Actions Concepts:**
| Concept | Description |
|---------|-------------|
| **Workflow** | YAML file in `.github/workflows/` |
| **Event** | Trigger (push, PR, schedule, manual) |
| **Job** | Set of steps on same runner |
| **Step** | Individual task (action or script) |
| **Action** | Reusable step (e.g., `actions/checkout@v4`) |
| **Runner** | Machine that executes jobs |
| **Secret** | Encrypted environment variable |
| **Artifact** | File produced by workflow |

---

## SECTION 4: GITLAB CI/CD

### Q9: Write a GitLab CI/CD pipeline.
**Answer:**

```yaml
# .gitlab-ci.yml
stages:
  - test
  - build
  - deploy-staging
  - deploy-production

variables:
  DOCKER_HOST: tcp://docker:2375
  IMAGE_TAG: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA

# Test Stage
test:
  stage: test
  image: node:18-alpine
  script:
    - npm ci
    - npm run lint
    - npm test
  coverage: '/Coverage: (\d+\.\d+)%/'
  artifacts:
    reports:
      junit: test-results.xml
  only:
    - merge_requests
    - main
    - develop

# Build Stage
build:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  before_script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
  script:
    - docker build -t $IMAGE_TAG .
    - docker push $IMAGE_TAG
  only:
    - main
    - develop

# Deploy to Staging
deploy-staging:
  stage: deploy-staging
  image: bitnami/kubectl:latest
  script:
    - kubectl config use-context staging
    - kubectl set image deployment/myapp myapp=$IMAGE_TAG -n staging
    - kubectl rollout status deployment/myapp -n staging
  environment:
    name: staging
    url: https://staging.example.com
  only:
    - develop

# Deploy to Production
deploy-production:
  stage: deploy-production
  image: bitnami/kubectl:latest
  script:
    - kubectl config use-context production
    - kubectl set image deployment/myapp myapp=$IMAGE_TAG -n production
    - kubectl rollout status deployment/myapp -n production
  environment:
    name: production
    url: https://www.example.com
  when: manual                     # Manual approval required
  only:
    - main
```

---

## SECTION 5: AWS CODEPIPELINE

### Q10: What is AWS CodePipeline and how does it work?
**Answer:**

```
AWS CI/CD Services:

┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│ CodeCommit   │──▶│ CodeBuild    │──▶│ CodeDeploy   │
│ (Source)     │   │ (Build/Test) │   │ (Deploy)     │
│ or GitHub    │   │              │   │              │
└──────────────┘   └──────────────┘   └──────────────┘
         └──────────────────┴──────────────────┘
                     CodePipeline
              (Orchestrates the pipeline)
```

| Service | Purpose | Alternative |
|---------|---------|-------------|
| **CodeCommit** | Git repository | GitHub, GitLab |
| **CodeBuild** | Build & test | Jenkins, GitHub Actions |
| **CodeDeploy** | Deploy to EC2/ECS/Lambda | Ansible, kubectl |
| **CodePipeline** | Orchestrate pipeline | Jenkins Pipeline |

**buildspec.yml (CodeBuild):**
```yaml
version: 0.2

phases:
  install:
    runtime-versions:
      nodejs: 18
    commands:
      - npm ci

  pre_build:
    commands:
      - echo "Logging in to ECR..."
      - aws ecr get-login-password | docker login --username AWS --password-stdin $ECR_REPO

  build:
    commands:
      - echo "Building Docker image..."
      - docker build -t $ECR_REPO:$CODEBUILD_RESOLVED_SOURCE_VERSION .
      - docker push $ECR_REPO:$CODEBUILD_RESOLVED_SOURCE_VERSION

  post_build:
    commands:
      - echo "Build completed"
      - printf '[{"name":"myapp","imageUri":"%s"}]' $ECR_REPO:$CODEBUILD_RESOLVED_SOURCE_VERSION > imagedefinitions.json

artifacts:
  files:
    - imagedefinitions.json
```

---

## SECTION 6: COMPARISON & CHOOSING CI/CD TOOLS

### Q11: Compare Jenkins, GitHub Actions, and GitLab CI/CD.
**Answer:**

| Feature | Jenkins | GitHub Actions | GitLab CI/CD |
|---------|---------|---------------|-------------|
| **Hosting** | Self-hosted | Cloud (GitHub) | Cloud/Self-hosted |
| **Config** | Jenkinsfile (Groovy) | YAML | YAML |
| **Plugins** | 1800+ plugins | GitHub Marketplace | Built-in features |
| **Free Tier** | Free (OSS) | 2000 min/month | 400 min/month |
| **Complexity** | High (setup/maintain) | Low | Low |
| **Docker** | Plugin required | Native | Native |
| **Secrets** | Credentials plugin | GitHub Secrets | CI/CD Variables |
| **Best For** | Complex enterprise | GitHub users | GitLab users |

---

## SECTION 7: SCENARIO-BASED QUESTIONS

### Q12: How would you design a CI/CD pipeline for a microservices application?
**Answer:**
```
Mono-repo or Multi-repo?

Option 1: Each microservice has its own repo + pipeline
─────────────────────────────────────────────────────
service-a/ (repo) → Pipeline A → Deploy service-a
service-b/ (repo) → Pipeline B → Deploy service-b
service-c/ (repo) → Pipeline C → Deploy service-c

Option 2: Mono-repo with path-triggered pipelines
─────────────────────────────────────────────────
monorepo/
├── services/
│   ├── service-a/ → Only trigger if service-a/ changed
│   ├── service-b/ → Only trigger if service-b/ changed
│   └── service-c/ → Only trigger if service-c/ changed
└── shared/        → Trigger all if shared/ changed

Key Design Decisions:
1. Each service builds its own Docker image
2. Each service has its own deployment manifest
3. Tests run independently per service
4. Shared libraries trigger dependent services
5. Use image tags (git SHA) for traceability
6. Environment promotion: dev → staging → prod
7. Automated rollback on health check failure
```

### Q13: A deployment failed in the CI/CD pipeline. How do you troubleshoot?
**Answer:**
```
1. CHECK PIPELINE LOGS
   - Which stage failed? (Build? Test? Deploy?)
   - Read the error message carefully

2. COMMON FAILURES:
   Build Stage:
   - Dependency installation failed (network, registry)
   - Docker build failed (Dockerfile error)
   - Compilation error

   Test Stage:
   - Unit test failure (code bug)
   - Integration test failure (service unavailable)
   - Flaky tests (intermittent failures)

   Deploy Stage:
   - Image pull error (wrong tag, auth issue)
   - Insufficient resources in cluster
   - Health check failed
   - Config/secret missing
   - Database migration failed

3. IMMEDIATE ACTIONS:
   - If production: ROLLBACK first, investigate later
   - Check recent code changes (git diff)
   - Check environment variables / secrets
   - Check infrastructure status (K8s, AWS)

4. PREVENTION:
   - Run same pipeline in staging first
   - Use `--dry-run` for deployments
   - Have automated rollback mechanisms
   - Monitor post-deployment health
```

### Q14: Explain deployment strategies in CI/CD.
**Answer:**

| Strategy | Description | Risk | Downtime |
|----------|-------------|------|----------|
| **Rolling Update** | Gradually replace instances | Low | Zero |
| **Blue/Green** | Two identical environments; switch traffic | Very Low | Zero |
| **Canary** | Route small % traffic to new version | Very Low | Zero |
| **Recreate** | Stop old, start new | High | Yes |
| **A/B Testing** | Route based on user attributes | Low | Zero |

```
Rolling Update:
[v1] [v1] [v1] → [v2] [v1] [v1] → [v2] [v2] [v1] → [v2] [v2] [v2]

Blue/Green:
[v1] [v1] [v1] ← Traffic
[v2] [v2] [v2]   (idle, testing)
Then switch:
[v1] [v1] [v1]   (idle, rollback target)
[v2] [v2] [v2] ← Traffic

Canary:
[v1] [v1] [v1] ← 90% traffic
[v2]            ← 10% traffic (monitor)
If OK: increase to 100%
```

---

## QUICK REVISION CHEAT SHEET

| Concept | Key Point |
|---------|-----------|
| CI | Frequently merge + auto build + auto test |
| CD (Delivery) | Always deployable, manual approval to prod |
| CD (Deployment) | Auto deploy to production |
| Jenkins | Self-hosted, Jenkinsfile, plugins |
| GitHub Actions | .github/workflows/, GitHub-native |
| GitLab CI | .gitlab-ci.yml, built-in features |
| Pipeline | Source → Build → Test → Deploy → Monitor |
| Jenkinsfile | Pipeline-as-code (Groovy) |
| Agent | Machine that runs CI/CD jobs |
| Artifact | Build output (Docker image, JAR, etc.) |
| Rolling Update | Gradual replacement, zero downtime |
| Blue/Green | Two environments, switch traffic |
| Canary | Small % traffic to new version |

---
