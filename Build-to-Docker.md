```bash
# Local build
npm install
npm run build

# Build Docker image
export DOCKER_BUILDKIT=1
docker buildx create --use
docker buildx build --platform linux/amd64 -t iamdual/html2pdf:latest .
docker buildx build --platform linux/amd64 -t iamdual/html2pdf:latest --push .
```
