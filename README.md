# python-nginx

Docker image definition for running Nginx with Python on Alpine Linux.

This repository provides a Dockerfile that builds Python from source on top of an Nginx Alpine image.

## Use in Dockerfile

```dockerfile
FROM ghcr.io/mesudip/python-nginx:latest
```
## Publishing

Both workflows run by hand (Actions, Run workflow) and push to `ghcr.io/mesudip/python-nginx:py<python>-nginx<nginx>-alpine<alpine>`.

- `Publish Docker image` builds on Docker Hub's `nginx:<version>` image.
- `Publish Docker image (nginx from source)` first builds that nginx image from the mainline Alpine Dockerfiles in [nginx/docker-nginx](https://github.com/nginx/docker-nginx), for an nginx release that Docker Hub does not have yet. amd64 and arm64 build on native runners.
