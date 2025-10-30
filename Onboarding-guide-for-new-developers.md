
This guide will help new developers to get started and follow our development practices.

## Prerequisites


- Python 3.13 or higher
- Git
- Docker Desktop
- kubectl
- Flux CLI

## Local Development Setup

### 1. Clone the Repository

```bash
git clone https://github.com/VictorVanO/Distributed-Systems-Project2025.git
cd Distributed-Systems-Project2025
```

### 2. Create Virtual Environment

```bash
python3.13 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Verify Installation

Run the test suite to ensure everything is set up correctly:

```bash
python app_test.py
```

You should see output indicating all tests passed.

### 5. Run the Application Locally

```bash
python app.py
```

The application will be available at `http://localhost:8080`. The contact management interface should load with two sample contacts.

## Project Structure

```
.
├── app.py                 # Main Flask application
├── app_test.py           # Unit tests
├── requirements.txt      # Python dependencies
├── Dockerfile            # Container configuration
├── docker-compose.yml    # Local development environment
├── nginx.conf            # Nginx reverse proxy configuration
├── .github/workflows/    # GitHub Actions CI/CD
├── k8s/                  # Kubernetes manifests
├── flux/                 # Flux CD configuration
└── .gitignore            # Git ignore rules
```

## Local Development with Docker Compose

### Start the Development Environment

```bash
docker-compose up -d
```

This will start:
- **Web Service**: Flask application on port 8080
- **Nginx Proxy**: Reverse proxy on port 80

Access the application at `http://localhost`.

### Stop the Environment

```bash
docker-compose down
```

### View Logs

```bash
docker-compose logs -f web      # Flask application logs
docker-compose logs -f nginx    # Nginx logs
```

## Development Workflow

### 1. Create a Feature Branch

```bash
git checkout -b feature/your-feature-name
```

Use descriptive branch names: `feature/add-delete-contact`, `fix/email-validation`, etc.

### 2. Make Your Changes

- Edit the code in your branch
- Keep changes focused and atomic
- Follow Python PEP 8 style guide
- Add tests for new functionality

### 3. Run Tests Locally

```bash
python app_test.py
```

Ensure all tests pass before committing.

### 4. Commit Your Changes

```bash
git add .
git commit -m "Clear commit message describing your changes"
```

### 5. Push and Create Pull Request

```bash
git push origin feature/your-feature-name
```

Then create a pull request on GitHub. The CI/CD pipeline will automatically run tests and build Docker images.

## CI/CD Pipeline

The GitHub Actions workflow automatically:

1. **Runs on**: Push to `main` and all pull requests to `main`
2. **Builds Docker images** with semantic versioning
3. **Runs unit tests** before deployment
4. **Pushes to Docker Hub** (on main branch only)
5. **Tests Docker images** (on pull requests)

See the [CI/CD Pipeline Details](https://github.com/VictorVanO/Distributed-Systems-Project2025/wiki/CI-CD-Pipeline-Details) wiki page for comprehensive information.

## Common Tasks

### Adding a New Dependency

1. Install the package: `pip install package-name`
2. Update requirements: `pip freeze > requirements.txt`
3. Commit both changes
4. The CI/CD pipeline will automatically rebuild Docker images

### Running Tests in Watch Mode

For development, you might want to run tests automatically on file changes:

```bash
pip install pytest-watch
ptw app_test.py
```

### Building Docker Image Locally

```bash
docker build -t scalable-project-app:dev .
docker run -p 8080:8080 scalable-project-app:dev
```

### Debugging

The Flask application runs in debug mode locally. You can set breakpoints and use the interactive debugger:

```python
import pdb; pdb.set_trace()
```

## Code Style and Standards

- Follow PEP 8 for Python code
- Use meaningful variable and function names
- Add docstrings to functions
- Keep functions small and focused
- Write tests for new features (minimum 80% coverage)

## Getting Help

- Check existing GitHub issues for similar problems
- Review pull requests to see how others have solved similar problems
- Ask in team discussions or raise questions in pull requests
- Refer to the Flask and Docker documentation

## Next Steps

After completing setup:

1. Read the [Cluster Setup Instructions](https://github.com/VictorVanO/Distributed-Systems-Project2025/wiki/CI-CD-Pipeline-Details) for deployment information
2. Familiarize yourself with the [CI/CD Pipeline Details](https://github.com/VictorVanO/Distributed-Systems-Project2025/wiki/CI-CD-Pipeline-Details)
3. Understand the [Monitoring & Scaling Setup](https://github.com/VictorVanO/Distributed-Systems-Project2025/wiki/CI-CD-Pipeline-Details)
4. Review the [Database Setup Guide](https://github.com/VictorVanO/Distributed-Systems-Project2025/wiki/CI-CD-Pipeline-Details) if working with data persistence

## Troubleshooting

### Port 8080 Already in Use

```bash
# Find process using port 8080
lsof -i :8080

# Kill the process
kill -9 <PID>
```

### Docker Issues

```bash
# Clean up all containers
docker-compose down -v

# Rebuild images
docker-compose build --no-cache
```

### Python Import Errors

Ensure you're in the virtual environment:

```bash
source venv/bin/activate
```

---

**Last Updated**: October 2025