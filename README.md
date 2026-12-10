# Node.js CI/CD Pipeline with GitHub Actions

DevOps Internship Task 1: test a Node.js app, build a Docker image and push it to Docker Hub automatically.

## Flow

Push to main -> test job -> build-and-push job -> image on Docker Hub

- The pipeline is in `.github/workflows/main.yml`.
- The image is built only if the test passes (`needs: test`).
- Each image is tagged `latest` and with the commit ID.
- Docker Hub login details are stored in GitHub Secrets.

## Files

- `app.js` - web server with `/` and `/health`
- `test/app.test.js` - automated test
- `Dockerfile` - builds the image

## Run locally

    npm test
    npm start

## Screenshots

![Pipeline](screenshots/pipeline.png)

![Docker Hub](screenshots/dockerhub.png)
