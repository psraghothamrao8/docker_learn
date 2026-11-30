# docker_learn

Hands-on DevOps practice: one small Flask app taken all the way through **Docker**, **Jenkins**, **Kubernetes** and **GitHub Actions**, with every config file commented line by line and a study guide that explains the why behind each step.

**Live page:** https://psraghothamrao8.github.io/docker_learn/ (the Flask page, pre-rendered to static HTML and deployed by GitHub Actions)

## What's inside

| File | What it does |
|:--|:--|
| `app.py` | Flask app that serves the page and reads a `SECRET_KEY` injected through the environment |
| `app2.py` | A minimal version of the same app, for quick container experiments |
| `test_app.py` | Pytest tests for the app |
| `Dockerfile` | Builds the app image on `python:3.9-slim` |
| `Dockerfile.test` | Clean, repeatable test environment used by Jenkins |
| `Jenkinsfile` | Declarative pipeline: fetch code, run tests in a container, build the image, deploy |
| `deployment.yaml` | Kubernetes Deployment (2 replicas) and a NodePort Service |
| `.github/workflows/deploy.yml` | CI/CD on GitHub: run tests, render the page to static HTML, deploy to GitHub Pages |
| `export_static.py` | Pre-renders the Flask page so it can be hosted on GitHub Pages |
| `commands.txt` | Every command used, from setting up Docker-in-Docker Jenkins to Minikube |
| `study.md` | The study guide: CI/CD, Docker, Jenkins, Kubernetes, and how they fit together |

## Run it

```bash
# Locally
pip install -r requirements.txt
python app.py                      # http://localhost:5000

# In Docker
docker build -t simple-app:latest .
docker run -p 5000:5000 -e SECRET_KEY=hello simple-app:latest

# On Kubernetes (Minikube)
eval $(minikube docker-env) && docker build -t simple-app:latest .
kubectl create secret generic app-secret --from-literal=secret-key=hello
kubectl apply -f deployment.yaml
minikube service simple-app-service   # opens the NodePort service
```

## The pipeline at a glance

```
git push ──► GitHub Actions ──► pytest ──► export_static.py ──► GitHub Pages
        └──► Jenkins (polls SCM) ──► tests in Dockerfile.test ──► docker build ──► kubectl apply
```

Start with [`study.md`](study.md) if you are learning this stack too.
