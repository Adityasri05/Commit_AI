# Dockerize a Machine Learning Inference API

Docker packages an application and its runtime dependencies into an image. For an ML inference service, this helps make the Python environment and application startup more consistent across development, testing, and deployment.

A container does not automatically make a model reproducible: the model artifact, preprocessing code, dependency versions, configuration, and hardware still matter.

## Example project layout

~~~text
ml-api/
├── app.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
└── models/
    └── model.joblib
~~~

Keep large or sensitive model artifacts outside the image when they need independent versioning or access control. The example below mounts the model directory at runtime.

## Dockerfile

~~~dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1     PYTHONUNBUFFERED=1     MODEL_PATH=/models/model.joblib

WORKDIR /app

RUN addgroup --system app && adduser --system --ingroup app app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY --chown=app:app app.py ./app.py

USER app
EXPOSE 8000

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
~~~

Pin compatible dependency versions in a lock file for repeatable builds. For stronger supply-chain reproducibility, pin the base image by digest and scan the resulting image for known vulnerabilities.

## Build and run

~~~bash
docker build -t ml-inference:local .

docker run --rm   -p 8000:8000   -v "$PWD/models:/models:ro"   -e MODEL_PATH=/models/model.joblib   ml-inference:local
~~~

The volume is mounted read-only so the service can load the model without modifying the artifact. Ensure the container's non-root user has permission to read the mounted files.

## Add a .dockerignore

~~~text
.git
.venv
__pycache__
.pytest_cache
.ipynb_checkpoints
.env
data/
outputs/
~~~

Exclude credentials, local environments, large raw datasets, and temporary files from the build context. Never copy secrets into an image layer.

## Production readiness

- **Health and readiness:** expose a lightweight health endpoint and distinguish process liveness from model-loaded readiness.
- **Input validation:** validate request schemas, feature order, types, and allowed ranges.
- **Security:** run as a non-root user, minimize installed packages, restrict network access, and use an appropriate read-only filesystem where possible.
- **Artifact identity:** log model version and checksum, not just a mutable filename.
- **Resources:** set CPU and memory limits based on load tests; GPU access requires compatible drivers and container runtime configuration.
- **Observability:** emit structured logs and measure latency, errors, request volume, and resource use.
- **Shutdown:** handle termination signals and allow in-flight requests to finish within a bounded grace period.

For production, use a multi-stage build if compilation tools are needed, keep runtime images small, and manage secrets through the deployment platform rather than environment files committed to Git.

## Common pitfalls

- Loading untrusted pickle or joblib artifacts.
- Baking large data or credentials into the image.
- Running as root unnecessarily.
- Using an unpinned dependency set.
- Assuming a successful container start means the model is ready.
- Ignoring CPU architecture and GPU runtime compatibility.
- Omitting model and preprocessing version metadata.

## Practice

Containerize an existing FastAPI prediction service. Add a health endpoint, mount a versioned model artifact read-only, and run a test request from outside the container. Rebuild after changing one dependency and record the image size and startup time.

## References

- [Docker: Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker: Build best practices](https://docs.docker.com/build/building/best-practices/)
- [FastAPI: Docker deployment](https://fastapi.tiangolo.com/deployment/docker/)

**Key takeaway:** A reliable ML container packages code and dependencies while treating model artifacts, secrets, health checks, and runtime resources as explicit deployment concerns.
