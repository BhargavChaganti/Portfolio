# DevOps Portfolio Project

## Project Overview
This project is a minimal, production-ready Flask application designed to demonstrate a complete automated DevOps CI/CD pipeline. It covers code development, unit testing, containerization using Docker, image registry hosting on DockerHub, and continuous deployment on Render.

## Features
- **Home Page (`/`)**: Main landing page displaying project highlights.
- **About Page (`/about`)**: Detailed breakdown of the project flow.
- **Health Route (`/health`)**: API endpoint returning `{"status": "healthy"}` for container monitoring.
- **Responsive UI**: Clean interface built using Vanilla HTML and CSS.
- **Automated Testing**: Unit test suite using `pytest`.
- **Dockerized**: Lightweight single-stage Docker build.
- **Continuous Integration & Deployment**: 3-job GitHub Actions workflow triggering automated Render deployment.

## Technologies Used
- **Backend Framework**: Python / Flask
- **Frontend**: HTML5, Vanilla CSS
- **Testing**: Pytest
- **Containerization**: Docker
- **Container Registry**: DockerHub (`bhargav497`)
- **CI/CD Automation**: GitHub Actions
- **Hosting Platform**: Render

## Folder Structure
```text
Portfolio/
├── app.py
├── test_app.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── README.md
├── templates/
│   ├── index.html
│   └── about.html
├── static/
│   └── style.css
└── .github/
    └── workflows/
        └── ci-cd.yml
```

## Running Locally

1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>
   cd Portfolio
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run tests:**
   ```bash
   pytest
   ```

4. **Start application:**
   ```bash
   python app.py
   ```
   Access the application at `http://localhost:5000`.

## Docker Commands

1. **Build Docker Image:**
   ```bash
   docker build -t portfolio-app .
   ```

2. **Run Docker Container:**
   ```bash
   docker run -p 5000:5000 portfolio-app
   ```

3. **Tag & Push to DockerHub Manually (Optional):**
   ```bash
   docker tag portfolio-app bhargav497/portfolio-app:latest
   docker push bhargav497/portfolio-app:latest
   ```

## GitHub Actions Workflow
The project features a single workflow file located at `.github/workflows/ci-cd.yml` with **3 sequential jobs**:

1. **Job 1 (Test)**: Installs Python dependencies and executes unit tests using `pytest`.
2. **Job 2 (Build & Push)**: Authenticates with DockerHub using GitHub Secrets, builds the Docker image, and pushes `bhargav497/portfolio-app:latest`.
3. **Job 3 (Deploy)**: Triggers the Render Web Service deployment hook upon successful image push.

## DockerHub
- **Username**: `bhargav497`
- **Repository Image**: `bhargav497/portfolio-app:latest`
- **Authentication**: Configured in GitHub Secrets via `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`.

## Render Deployment
1. Create a new **Web Service** on Render selecting **Deploy an existing image from a registry**.
2. Image URL: `docker.io/bhargav497/portfolio-app:latest`.
3. Set Port to `5000`.
4. Copy the **Deploy Hook URL** from Render settings and add it as `RENDER_DEPLOY_HOOK_URL` in your GitHub Repository Secrets.

## CI/CD Architecture
```text
Local Project
      │
git add -> git commit -> git push
      │
      ▼
GitHub Repository
      │
GitHub Actions Workflow (.github/workflows/ci-cd.yml)
      │
 ┌──────────────┐
 │ Job 1: Test  │
 └──────────────┘
        │
        ▼
 ┌─────────────────────────────┐
 │ Job 2: Build & Push Image   │
 └─────────────────────────────┘
        │
        ▼
 Push Image to DockerHub (bhargav497/portfolio-app:latest)
        │
        ▼
 ┌─────────────────────────────┐
 │ Job 3: Deploy to Render     │
 └─────────────────────────────┘
        │
        ▼
Render pulls latest Docker image & deploys live application
```
