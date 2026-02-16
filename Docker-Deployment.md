# Docker Deployment

This guide covers deploying Dasheeo using Docker and Docker Compose.

## Prerequisites

- Docker Engine 20.10+
- Docker Compose 2.0+

## Quick Deploy with Docker Compose

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd dasheeo
   ```

2. **Create environment file**
   ```bash
   cp .env.example .env
   ```

3. **Configure environment variables**
   Edit `.env` with your service configurations:
   ```env
   SERVICE_URL=http://your-service:8080
   SERVICE_API_KEY=your_api_key_here
   ```

4. **Start the container**
   ```bash
   docker-compose up -d
   ```

5. **Access the dashboard**
   Open [http://localhost:3000](http://localhost:3000)

## Docker Compose Configuration

The default `docker-compose.yml`:

```yaml
version: '3.8'

services:
  dasheeo:
    build: .
    ports:
      - "3000:3000"
    env_file:
      - .env
    restart: unless-stopped
    volumes:
      - ./config:/app/config
```

### Custom Port

To use a different port, modify the `docker-compose.yml`:

```yaml
ports:
  - "8080:3000"  # Access on port 8080
```

## Manual Docker Build

If you prefer to build and run manually:

```bash
# Build the image
docker build -t dasheeo .

# Run the container
docker run -d \
  --name dasheeo \
  -p 3000:3000 \
  --env-file .env \
  --restart unless-stopped \
  dasheeo
```

## Container Management

### View logs
```bash
docker-compose logs -f
```

### Stop the container
```bash
docker-compose down
```

### Restart the container
```bash
docker-compose restart
```

### Update to latest version
```bash
docker-compose pull
docker-compose up -d
```

## Persistent Data

Dashboard configuration is stored in browser local storage. To persist widget layouts and settings across container restarts, they are automatically saved client-side.

## Troubleshooting

### Container won't start
- Check logs: `docker-compose logs`
- Verify port 3000 is not in use: `netstat -an | grep 3000`
- Ensure `.env` file exists and is properly formatted

### Can't connect to services
- Verify service URLs in `.env` are accessible from the container
- Use Docker network names for services in the same compose file
- Check firewall rules if services are on different hosts

## Network Configuration

If your services are in a custom Docker network:

```yaml
services:
  dasheeo:
    build: .
    ports:
      - "3000:3000"
    networks:
      - homelab
    env_file:
      - .env

networks:
  homelab:
    external: true
```
