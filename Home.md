# Getting Started with Dasheeo

Dasheeo is a customizable dashboard for homelab environments, built with Next.js, React, TypeScript, and Material-UI.

## Prerequisites

- Node.js 18+ and npm
- Docker and Docker Compose (for containerized deployment)

## Quick Start

### Local Development

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd dasheeo
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` and configure your service URLs and API keys.

4. **Start the development server**
   ```bash
   npm run dev
   ```

5. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

### Production Build

```bash
npm run build
npm start
```

## Next Steps

- [Docker Deployment](https://github.com/glenc93/dasheeo/wiki/Docker-Deployment)
- [Configuration Guide](./configuration.md)
- [Creating Custom Widgets](./custom-widgets.md)