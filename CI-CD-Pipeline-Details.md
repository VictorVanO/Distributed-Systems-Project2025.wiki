This guide provides comprehensive information about the automated CI/CD pipeline that handles testing, building, and deployment.

## Pipeline Overview

The CI/CD pipeline is implemented using **GitHub Actions** and automatically triggers on:
- **Push events** to the `main` branch
- **Pull request events** targeting the `main` branch

The workflow file is located at [`.github/workflows/docker-image.yml`](https://github.com/VictorVanO/Distributed-Systems-Project2025/blob/main/.github/workflows/docker-image.yml).

## Pipeline Stages

### 1. Checkout Code

```yaml
- uses: actions/checkout@v4
```

The pipeline starts by checking out the repository code at the commit being built.

### 2. Python Setup

```yaml
- name: Set up Python
  uses: actions/setup-python@v4
  with:
    python-version: '3.13'
```

Installs Python 3.13, matching the production environment and Dockerfile specification.

### 3. Install Dependencies

```yaml
- name: Install dependencies
  run: |
    python -m pip install --upgrade pip
    pip install -r requirements.txt
```

Upgrades pip and installs all dependencies from `requirements.txt`.

### 4. Run Unit Tests

```yaml
- name: Run unit tests
  run: python app_test.py
```

Executes all unit tests defined in [`app_test.py`](https://github.com/VictorVanO/Distributed-Systems-Project2025/blob/main/app_test.py). The pipeline fails if any test fails, preventing broken code from being merged.

### 5. Set up Docker Buildx

```yaml
- name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v3
```

Initializes Docker Buildx, which enables advanced Docker image building features including multi-platform builds and build caching.

### 6. Login to Docker Hub

```yaml
- name: Login to Docker Hub
  if: github.event_name == 'push' && github.ref == 'refs/heads/main'
  uses: docker/login-action@v3
  with:
    username: ${{ secrets.DOCKERHUB_USERNAME }}
    password: ${{ secrets.DOCKERHUB_TOKEN }}
```

Authenticates with Docker Hub. This step only executes on pushes to the main branch (not on pull requests).

**Secret Configuration:**
- `DOCKERHUB_USERNAME`: Your Docker Hub username
- `DOCKERHUB_TOKEN`: Docker Hub personal access token (not your password)

### 7. Build and Push Docker Image (Main Branch)

```yaml
- name: Build and Push Docker image
  uses: docker/build-push-action@v5
  with:
    context: .
    push: ${{ github.event_name == 'push' && github.ref == 'refs/heads/main' }}
    tags: |
      ${{ secrets.DOCKERHUB_USERNAME }}/scalable-project-app:latest
      ${{ secrets.DOCKERHUB_USERNAME }}/scalable-project-app:1.1.${{ github.run_number }}
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

**On Main Branch Pushes:**
- Builds Docker image from Dockerfile
- Pushes to Docker Hub with two tags:
  - `latest`: Always points to the most recent build
  - `1.1.{run_number}`: Semantic versioning for historical tracking
- Uses GitHub Actions cache for faster rebuilds

### 8. Build Docker Image Locally (Pull Requests)

```yaml
- name: Build Docker image locally for testing
  if: github.event_name == 'pull_request'
  uses: docker/build-push-action@v5
  with:
    context: .
    push: false
    tags: scalable-project-app:test
```

On pull requests, builds the Docker image locally without pushing to Docker Hub. This ensures the Dockerfile is valid before merging.

### 9. Test Docker Image (Pull Requests)

```yaml
- name: Test Docker image
  if: github.event_name == 'pull_request'
  run: |
    docker build -t scalable-project-app:test .
    docker run -d -p 8080:8080 --name test_app scalable-project-app:test
    sleep 5
    curl --fail http://localhost:8080/ || (docker logs test_app && exit 1)
    docker rm -f test_app
```

**Testing Process:**
1. Builds the Docker image
2. Runs a container in detached mode
3. Waits 5 seconds for the application to start
4. Makes an HTTP request to the root endpoint
5. Logs container output if the test fails
6. Cleans up the container

This ensures the application starts correctly and responds to HTTP requests before merging.

## Pipeline Execution Flow

### For Pull Requests:
```
Checkout → Python Setup → Install Dependencies → Run Tests → 
Setup Docker Buildx → Build Docker Image → Test Docker Image
```

### For Main Branch Pushes:
```
Checkout → Python Setup → Install Dependencies → Run Tests → 
Setup Docker Buildx → Login to Docker Hub → Build & Push Docker Image
```

## Debugging Failed Pipelines

### Common Issues

**Test Failure:**
- Check `Run unit tests` logs
- Ensure local tests pass before pushing
- Run `python app_test.py` locally

**Docker Build Failure:**
- Verify Dockerfile is valid
- Check that `requirements.txt` exists and is correct
- Ensure all referenced files exist

**Docker Hub Push Failure:**
- Verify Docker Hub credentials are correct
- Check Docker Hub token hasn't expired
- Ensure Docker Hub username matches the secret value

### Rerun a Failed Pipeline

1. Navigate to the failed workflow run
2. Click **Re-run all jobs** or **Re-run failed jobs**
3. Monitor the execution

## Integration with Flux CD

After an image is pushed to Docker Hub, **Flux CD** automatically detects the new image and updates the Kubernetes deployment:

1. Flux CD checks Docker Hub every 1 minute
2. Detects new image matching the semver policy (`>=1.0.0`)
3. Creates a commit with the new image tag
4. Pushes to the main branch
5. Kubernetes automatically deploys the new image

**Image Update Timeline:**
- Code pushed to main: T+0 minutes
- CI/CD pipeline runs: T+1-3 minutes
- Image pushed to Docker Hub: T+3-5 minutes
- Flux CD detects new image: T+5-6 minutes
- Deployment updated: T+6-7 minutes

## Manual Docker Build and Push

If you need to build and push manually:

```bash
# Build image
docker build -t vic20253/scalable-project-app:1.1.custom .

# Login to Docker Hub
docker login

# Push image
docker push vic20253/scalable-project-app:1.1.custom
```

---

**Last Updated**: October 2025