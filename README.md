# Coffee Bud Frontend

## Run the app

1. Duplicate `env.example` to `.env` file and update server port if needed
2. Build and run Docker container:
  ```bash
  docker build -f Dockerfile.dev -t coffeebud-frontend .
  docker run -p 5173:5173 -v $(pwd):/app -v /app/node_modules coffeebud-frontend
  ```
