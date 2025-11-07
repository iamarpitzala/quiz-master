# Quixzap

A modern, scalable microservices-based communication platform built with Go, featuring real-time chat capabilities, user management, and notifications.

## Architecture

Quixzap follows a microservices architecture with the following components:

### Services

- **API Gateway** - Central entry point for all API requests with WebSocket support
- **Auth Service** - Authentication and authorization management
- **User Service** - User profile and account management
- **Chat Service** - Real-time messaging functionality
- **Widget Service** - Embeddable chat widgets
- **Notification Service** - Multi-channel notification delivery
- **Subscription Service** - Subscription and plan management
- **Worker Service** - Background job processing

### Technology Stack

- **Language**: Go 1.23.5
- **Web Framework**: Gin
- **Database**: MySQL 8.0 (with read replica support)
- **Cache**: Redis 7
- **Message Queue**: Kafka
- **ORM**: GORM
- **Authentication**: JWT (golang-jwt)
- **Email**: SMTP via go-gomail

## Features

- Microservices architecture for scalability
- Real-time communication via WebSocket
- JWT-based authentication with refresh tokens
- MySQL master-replica setup for read/write separation
- Redis caching layer
- Kafka for event-driven communication
- CORS support for web clients
- Structured logging
- Docker containerization

## Project Structure

```
quixzap/
├── api/                    # API definitions and proto files
├── api-gateway/            # API Gateway service
│   ├── cmd/                # Entry points
│   ├── internal/           # Handlers, middleware, routes
│   └── ws/                 # WebSocket implementation
├── app/                    # Shared application code
│   ├── appcontext/         # Application context
│   ├── common/             # Common utilities
│   ├── config/             # Configuration management
│   ├── migrations/         # Database migrations
│   ├── models/             # Data models
│   ├── repositories/       # Data access layer
│   ├── services/           # Business logic
│   ├── storage/            # Storage implementations
│   ├── templates/          # Email/notification templates
│   └── utils/              # Utility functions
├── services/               # Microservices
│   ├── auth-service/
│   ├── chat-service/
│   ├── notification-service/
│   ├── subscription-service/
│   ├── user-service/
│   ├── widget-service/
│   └── worker-service/
├── infra/                  # Infrastructure configuration
│   └── docker/             # Docker compose and Dockerfile
├── pkg/                    # Shared packages
├── public/                 # Static files
└── scripts/                # Build and deployment scripts
```

## Prerequisites

- Go 1.23.5 or higher
- Docker and Docker Compose
- MySQL 8.0
- Redis 7
- Kafka (optional, for event processing)

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Uttamnath64/quixzap.git
cd quixzap
```

### 2. Environment Configuration

Copy the example environment file and configure it:

```bash
cp .env.example .env
```

Update the `.env` file with your configuration:

```env
# MySQL Configuration
MYSQL_USER=root
MYSQL_PASSWORD=root
MYSQL_HOST=quixzap-mysql
MYSQL_PORT=3308
MYSQL_DB_MAIN=quixzap
MYSQL_LOG_DB=quixzap_log

# Redis Configuration
REDIS_HOST=quixzap-redis
REDIS_PORT=6380
REDIS_PASSWORD=redispass

# Application Configuration
APP_PORT=8081
ENVIRONMENT=DEVELOPMENT
CLIENT_ORIGIN=http://localhost:3000

# SMTP Configuration
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_EMAIL=your-email@example.com
SMTP_PASSWORD=your-password

# JWT Configuration (use your own keys in production)
ACCESS_TOKEN_EXPIRED=1h
REFRESH_TOKEN_EXPIRED=168h
```

### 3. Running with Docker

Start all services using Docker Compose:

```bash
cd infra/docker
docker-compose up -d
```

This will start:
- MySQL database (port 3308)
- Redis cache (port 6380)
- Quixzap application (port 8081)

### 4. Running Locally

Install dependencies:

```bash
go mod download
```

Run database migrations:

```bash
# Add migration command here
```

Start the API Gateway:

```bash
./scripts/start.sh
```

Or start individual services:

```bash
# API Gateway
go run api-gateway/cmd/main.go

# Worker/Consumer
./scripts/start-consumer.sh
```

## API Documentation

The API Gateway runs on port `8081` by default.

### Routes

- **Admin Routes**: `/api/v1/admin/*`
- **Customer Routes**: `/api/v1/customer/*`
- **Superadmin Routes**: `/api/v1/superadmin/*`
- **Widget Routes**: `/api/v1/widget/*`
- **Main Routes**: `/api/v1/*`

### WebSocket

WebSocket connections are available for real-time communication.

## Development

### Running Tests

```bash
go test ./...
```

### Building

```bash
go build -o bin/quixzap api-gateway/cmd/main.go
```

## Deployment

### Docker Production Build

```bash
cd infra/docker
docker-compose up -d --build
```

### Environment Variables

Ensure all required environment variables are set in production:

- Database credentials
- Redis configuration
- JWT keys (generate secure keys)
- SMTP settings
- Application ports and origins

## Configuration

### Database

The application supports:
- **Write operations**: Primary MySQL instance
- **Read operations**: Read replica (optional)

Configure DSNs in `.env`:
```
MYSQL_MAIN_DNS=user:password@tcp(host:port)/dbname
MYSQL_MAIN_READ_DNS=user:password@tcp(host:port)/dbname
```

### Redis

Redis is used for:
- Session management
- Caching
- Rate limiting

### Kafka

Kafka is used for:
- Event-driven communication between services
- Asynchronous task processing

## Security

- JWT tokens with configurable expiration
- Password hashing with bcrypt
- CORS protection
- Environment-based configuration
- Secure cookie handling

**Important**:
- Generate your own JWT keys for production
- Never commit `.env` files to version control
- Use strong database passwords
- Enable SSL/TLS for production deployments

## Monitoring and Logging

Logs are stored in the `logs/` directory. The application uses structured logging with different log levels.

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

[Add your license here]

## Support

For issues and questions, please open an issue in the GitHub repository.

## Authors

- Uttam Nath - [@Uttamnath64](https://github.com/Uttamnath64)
