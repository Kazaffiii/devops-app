# devops-app

Small Flask app with a /health endpoint, containerized with Docker.

## Run locally
pip install -r requirements.txt
python app.py

## Run with Docker
docker build -t devops-app .
docker run -p 5000:5000 devops-app

Then open http://127.0.0.1:5000/health

## Roadmap
- Jenkins CI pipeline
- Kubernetes deployment
