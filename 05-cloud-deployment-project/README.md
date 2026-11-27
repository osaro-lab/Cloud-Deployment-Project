# Cloud Deployment Project

A small Flask service packaged with Docker and checked automatically using GitHub Actions. It is a deployment-learning project; it does not deploy itself to a cloud account.

## Features
- Flask JSON application with a health endpoint.
- Docker image using a slim Python base image.
- Non-root runtime user.
- Gunicorn production WSGI server.
- GitHub Actions CI workflow runs automated tests on pushes and pull requests.
- Deployment notes for AWS and Google Cloud.

## Run without Docker
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python app.py
```
Open `http://127.0.0.1:8000/health`.

## Run with Docker
```bash
docker build -t cloud-deployment-demo .
docker run --rm -p 8000:8000 cloud-deployment-demo
```
Then visit `http://localhost:8000`.

## Test
```bash
pytest -q
```

## CI/CD workflow
`.github/workflows/ci.yml` runs tests on pushes and pull requests. This is continuous integration. A deployment job can be added after selecting a hosting service and configuring its secrets securely.

## Cloud deployment learning path
- **AWS:** Build and push the image to Amazon ECR, then deploy to App Runner or ECS. Use an IAM role with least privilege.
- **Google Cloud:** Build and push the image to Artifact Registry, then deploy to Cloud Run.
- Store credentials in the platform's secret manager or GitHub Actions secrets; never commit credentials or `.env` files.

## Production checklist
Use HTTPS, configure health checks, pin dependencies, scan container images, set resource limits, add logging/monitoring, and use managed secrets.
