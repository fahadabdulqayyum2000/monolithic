# Monorepo Project

A monolithic repository containing frontend applications, backend services, and infrastructure configurations.

## Project Structure

```
.
├── frontend/
│   ├── web/          # Web application
│   ├── mobile/       # Mobile application
│   └── admin/        # Admin dashboard
├── backend/          # Backend API and services
├── infrastructure/   # Infrastructure as Code (IaC) configurations
└── package.json      # Root workspace configuration
```

## Getting Started

### Prerequisites

- Node.js >= 18.0.0
- npm >= 9.0.0

### Installation

Install all dependencies for all workspaces:

```bash
npm install
```

### Development

Run development servers for each application:

```bash
# Web frontend
npm run dev:web

# Mobile frontend
npm run dev:mobile

# Admin dashboard
npm run dev:admin

# Backend API
npm run dev:backend
```

### Building

Build all applications:

```bash
npm run build:all
```

### Testing

Run tests for all workspaces:

```bash
npm run test:all
```

## Workspaces

This monorepo uses npm workspaces to manage multiple packages:

- `frontend/web` - Web application
- `frontend/mobile` - Mobile application
- `frontend/admin` - Admin dashboard
- `backend` - Backend services
- `infrastructure` - Infrastructure configurations

## Contributing

1. Create a feature branch
2. Make your changes
3. Submit a pull request

## License

ISC

