# apprunner_python

A minimal Flask web service packaged for [AWS App Runner](https://aws.amazon.com/apprunner/). It returns a single "Hello, World" response on `/` and listens on port 8080.

## Files

| File | Purpose |
|---|---|
| `app.py` | Flask app with one route |
| `requirements.txt` | Python dependencies |
| `Dockerfile` | Container image (Python 3.12 slim) |

## Run locally

```bash
pip install -r requirements.txt
python app.py
# http://localhost:8080
```

With Docker:

```bash
docker build -t apprunner-python .
docker run -p 8080:8080 apprunner-python
```

## Deploy to App Runner

1. Push the image to Amazon ECR.
2. In the App Runner console, create a service from that ECR image and set the port to **8080**.

App Runner provisions HTTPS, load balancing and autoscaling for the service.
