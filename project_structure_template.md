# Project Structure Template
## Sports Streaming Website (JalaLive Clone)

### Complete Project Structure

```
sports-streaming-platform/
├── README.md
├── docker-compose.yml
├── .env.example
├── .gitignore
│
├── frontend/                          # Vue.js Frontend
│   ├── public/
│   │   ├── index.html
│   │   ├── favicon.ico
│   │   └── manifest.json
│   ├── src/
│   │   ├── main.js
│   │   ├── App.vue
│   │   ├── assets/
│   │   │   ├── css/
│   │   │   │   ├── global.css
│   │   │   │   ├── variables.css
│   │   │   │   └── themes/
│   │   │   │       ├── dark.css
│   │   │   │       └── light.css
│   │   │   ├── images/
│   │   │   └── icons/
│   │   ├── components/
│   │   │   ├── common/
│   │   │   │   ├── Header.vue
│   │   │   │   ├── Sidebar.vue
│   │   │   │   ├── Footer.vue
│   │   │   │   ├── Loading.vue
│   │   │   │   └── ErrorBoundary.vue
│   │   │   ├── navigation/
│   │   │   │   ├── TopNavigation.vue
│   │   │   │   ├── SideNavigation.vue
│   │   │   │   ├── SearchBar.vue
│   │   │   │   └── UserMenu.vue
│   │   │   ├── streaming/
│   │   │   │   ├── VideoPlayer.vue
│   │   │   │   ├── StreamControls.vue
│   │   │   │   ├── QualitySelector.vue
│   │   │   │   ├── FullscreenToggle.vue
│   │   │   │   └── StreamInfo.vue
│   │   │   ├── chat/
│   │   │   │   ├── ChatContainer.vue
│   │   │   │   ├── ChatMessage.vue
│   │   │   │   ├── ChatInput.vue
│   │   │   │   ├── EmojiPicker.vue
│   │   │   │   ├── UserList.vue
│   │   │   │   └── ChatModeration.vue
│   │   │   ├── user/
│   │   │   │   ├── LoginForm.vue
│   │   │   │   ├── RegisterForm.vue
│   │   │   │   ├── UserProfile.vue
│   │   │   │   ├── UserAvatar.vue
│   │   │   │   └── PasswordReset.vue
│   │   │   ├── match/
│   │   │   │   ├── MatchCard.vue
│   │   │   │   ├── MatchList.vue
│   │   │   │   ├── MatchDetails.vue
│   │   │   │   ├── LiveScore.vue
│   │   │   │   └── MatchSchedule.vue
│   │   │   └── admin/
│   │   │       ├── AdminDashboard.vue
│   │   │       ├── UserManagement.vue
│   │   │       ├── StreamManagement.vue
│   │   │       ├── MatchManagement.vue
│   │   │       └── Analytics.vue
│   │   ├── views/
│   │   │   ├── Home.vue
│   │   │   ├── Live.vue
│   │   │   ├── Schedule.vue
│   │   │   ├── Sports/
│   │   │   │   ├── Football.vue
│   │   │   │   ├── Basketball.vue
│   │   │   │   └── Tennis.vue
│   │   │   ├── Auth/
│   │   │   │   ├── Login.vue
│   │   │   │   ├── Register.vue
│   │   │   │   └── ForgotPassword.vue
│   │   │   ├── User/
│   │   │   │   ├── Profile.vue
│   │   │   │   ├── Settings.vue
│   │   │   │   └── Favorites.vue
│   │   │   ├── Admin/
│   │   │   │   ├── Dashboard.vue
│   │   │   │   ├── Users.vue
│   │   │   │   ├── Streams.vue
│   │   │   │   └── Reports.vue
│   │   │   └── Error/
│   │   │       ├── 404.vue
│   │   │       └── 500.vue
│   │   ├── router/
│   │   │   ├── index.js
│   │   │   ├── guards.js
│   │   │   └── routes/
│   │   │       ├── auth.js
│   │   │       ├── admin.js
│   │   │       └── public.js
│   │   ├── store/
│   │   │   ├── index.js
│   │   │   ├── modules/
│   │   │   │   ├── auth.js
│   │   │   │   ├── streaming.js
│   │   │   │   ├── chat.js
│   │   │   │   ├── matches.js
│   │   │   │   └── ui.js
│   │   │   └── plugins/
│   │   │       └── persistence.js
│   │   ├── services/
│   │   │   ├── api.js
│   │   │   ├── auth.js
│   │   │   ├── streaming.js
│   │   │   ├── chat.js
│   │   │   ├── socket.js
│   │   │   └── storage.js
│   │   ├── utils/
│   │   │   ├── constants.js
│   │   │   ├── helpers.js
│   │   │   ├── validators.js
│   │   │   ├── formatters.js
│   │   │   └── permissions.js
│   │   ├── composables/
│   │   │   ├── useAuth.js
│   │   │   ├── useSocket.js
│   │   │   ├── useStreaming.js
│   │   │   ├── useChat.js
│   │   │   └── useTheme.js
│   │   └── plugins/
│   │       ├── element-plus.js
│   │       ├── socket.js
│   │       └── video.js
│   ├── package.json
│   ├── vite.config.js
│   ├── Dockerfile
│   └── nginx.conf
│
├── backend/                           # Node.js Backend
│   ├── src/
│   │   ├── app.js
│   │   ├── server.js
│   │   ├── config/
│   │   │   ├── database.js
│   │   │   ├── redis.js
│   │   │   ├── jwt.js
│   │   │   └── upload.js
│   │   ├── controllers/
│   │   │   ├── authController.js
│   │   │   ├── userController.js
│   │   │   ├── streamController.js
│   │   │   ├── matchController.js
│   │   │   ├── chatController.js
│   │   │   └── adminController.js
│   │   ├── middleware/
│   │   │   ├── auth.js
│   │   │   ├── validation.js
│   │   │   ├── rateLimit.js
│   │   │   ├── cors.js
│   │   │   ├── upload.js
│   │   │   └── errorHandler.js
│   │   ├── models/
│   │   │   ├── User.js
│   │   │   ├── Channel.js
│   │   │   ├── Match.js
│   │   │   ├── ChatMessage.js
│   │   │   └── ChatRoom.js
│   │   ├── routes/
│   │   │   ├── index.js
│   │   │   ├── auth.js
│   │   │   ├── users.js
│   │   │   ├── streams.js
│   │   │   ├── matches.js
│   │   │   ├── chat.js
│   │   │   └── admin.js
│   │   ├── services/
│   │   │   ├── authService.js
│   │   │   ├── streamService.js
│   │   │   ├── chatService.js
│   │   │   ├── emailService.js
│   │   │   ├── smsService.js
│   │   │   └── uploadService.js
│   │   ├── socket/
│   │   │   ├── index.js
│   │   │   ├── chatHandlers.js
│   │   │   ├── streamHandlers.js
│   │   │   └── authHandlers.js
│   │   ├── utils/
│   │   │   ├── logger.js
│   │   │   ├── validators.js
│   │   │   ├── helpers.js
│   │   │   └── constants.js
│   │   └── database/
│   │       ├── migrations/
│   │       ├── seeders/
│   │       └── schema.sql
│   ├── tests/
│   │   ├── unit/
│   │   ├── integration/
│   │   └── e2e/
│   ├── package.json
│   ├── Dockerfile
│   └── .env.example
│
├── streaming-server/                  # Streaming Infrastructure
│   ├── nginx-rtmp/
│   │   ├── nginx.conf
│   │   ├── Dockerfile
│   │   └── scripts/
│   ├── hls/
│   │   └── segments/
│   └── recordings/
│
├── database/                          # Database Scripts
│   ├── init.sql
│   ├── migrations/
│   │   ├── 001_create_users.sql
│   │   ├── 002_create_channels.sql
│   │   ├── 003_create_matches.sql
│   │   └── 004_create_chat.sql
│   └── seeds/
│       ├── users.sql
│       ├── channels.sql
│       └── matches.sql
│
├── docs/                              # Documentation
│   ├── API.md
│   ├── DEPLOYMENT.md
│   ├── DEVELOPMENT.md
│   └── ARCHITECTURE.md
│
├── scripts/                           # Utility Scripts
│   ├── deploy.sh
│   ├── backup.sh
│   ├── setup.sh
│   └── test.sh
│
└── monitoring/                        # Monitoring & Logging
    ├── prometheus/
    ├── grafana/
    └── logs/
```

### Key Files Content Examples

#### 1. Frontend Package.json
```json
{
  "name": "sports-streaming-frontend",
  "version": "1.0.0",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "test": "vitest",
    "lint": "eslint . --ext .vue,.js,.jsx,.cjs,.mjs,.ts,.tsx,.cts,.mts --fix"
  },
  "dependencies": {
    "vue": "^3.3.4",
    "vue-router": "^4.2.4",
    "pinia": "^2.1.6",
    "element-plus": "^2.3.8",
    "@element-plus/icons-vue": "^2.1.0",
    "socket.io-client": "^4.7.2",
    "hls.js": "^1.4.10",
    "video.js": "^8.5.2",
    "axios": "^1.4.0",
    "dayjs": "^1.11.9",
    "lodash": "^4.17.21"
  },
  "devDependencies": {
    "@vitejs/plugin-vue": "^4.2.3",
    "vite": "^4.4.5",
    "eslint": "^8.45.0",
    "eslint-plugin-vue": "^9.15.1",
    "sass": "^1.64.1",
    "vitest": "^0.34.1"
  }
}
```

#### 2. Backend Package.json
```json
{
  "name": "sports-streaming-backend",
  "version": "1.0.0",
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js",
    "test": "jest",
    "migrate": "node src/database/migrate.js",
    "seed": "node src/database/seed.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "socket.io": "^4.7.2",
    "prisma": "^5.1.1",
    "@prisma/client": "^5.1.1",
    "jsonwebtoken": "^9.0.1",
    "bcryptjs": "^2.4.3",
    "cors": "^2.8.5",
    "helmet": "^7.0.0",
    "multer": "^1.4.5-lts.1",
    "redis": "^4.6.7",
    "nodemailer": "^6.9.4",
    "twilio": "^4.14.0",
    "joi": "^17.9.2",
    "rate-limiter-flexible": "^2.4.2",
    "winston": "^3.10.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.1",
    "jest": "^29.6.2",
    "supertest": "^6.3.3"
  }
}
```

#### 3. Docker Compose Configuration
```yaml
version: '3.8'

services:
  # Frontend
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./ssl:/etc/nginx/ssl
    depends_on:
      - backend
    networks:
      - app-network

  # Backend API
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://postgres:password@postgres:5432/sportsstream
      - REDIS_URL=redis://redis:6379
      - JWT_SECRET=your-super-secret-jwt-key
    depends_on:
      - postgres
      - redis
    networks:
      - app-network
    volumes:
      - ./uploads:/app/uploads

  # Database
  postgres:
    image: postgres:15-alpine
    environment:
      - POSTGRES_DB=sportsstream
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./database/init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - app-network

  # Redis Cache
  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    networks:
      - app-network

  # Nginx RTMP for streaming
  nginx-rtmp:
    build:
      context: ./streaming-server/nginx-rtmp
      dockerfile: Dockerfile
    ports:
      - "1935:1935"  # RTMP
      - "8080:8080"  # HLS
    volumes:
      - ./streaming-server/hls:/var/hls
      - ./streaming-server/recordings:/var/recordings
    networks:
      - app-network

  # Monitoring
  prometheus:
    image: prom/prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus:/etc/prometheus
    networks:
      - app-network

  grafana:
    image: grafana/grafana
    ports:
      - "3001:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana_data:/var/lib/grafana
    networks:
      - app-network

volumes:
  postgres_data:
  redis_data:
  grafana_data:

networks:
  app-network:
    driver: bridge
```

#### 4. Environment Variables Template
```bash
# .env.example

# Application
NODE_ENV=development
PORT=3000
APP_URL=http://localhost:3000
FRONTEND_URL=http://localhost:8080

# Database
DATABASE_URL=postgresql://postgres:password@localhost:5432/sportsstream

# Redis
REDIS_URL=redis://localhost:6379

# JWT
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
JWT_EXPIRES_IN=7d

# File Upload
UPLOAD_MAX_SIZE=10485760  # 10MB
UPLOAD_ALLOWED_TYPES=image/jpeg,image/png,image/gif

# Email Service (NodeMailer)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password

# SMS Service (Twilio)
TWILIO_ACCOUNT_SID=your-twilio-account-sid
TWILIO_AUTH_TOKEN=your-twilio-auth-token
TWILIO_PHONE_NUMBER=+1234567890

# AWS S3 (Optional for file storage)
AWS_ACCESS_KEY_ID=your-aws-access-key
AWS_SECRET_ACCESS_KEY=your-aws-secret-key
AWS_REGION=us-east-1
AWS_S3_BUCKET=your-s3-bucket-name

# Streaming
RTMP_SERVER_URL=rtmp://localhost:1935/live
HLS_BASE_URL=http://localhost:8080/hls

# Rate Limiting
RATE_LIMIT_WINDOW=15  # minutes
RATE_LIMIT_MAX_REQUESTS=100

# Logging
LOG_LEVEL=info
LOG_FILE=logs/app.log

# CORS
CORS_ORIGIN=http://localhost:8080

# Session
SESSION_SECRET=your-session-secret-key
```

#### 5. Setup Script
```bash
#!/bin/bash
# scripts/setup.sh

echo "🚀 Setting up Sports Streaming Platform..."

# Check if Docker is installed
if ! command -v docker &> /dev/null; then
    echo "❌ Docker is not installed. Please install Docker first."
    exit 1
fi

# Check if Docker Compose is installed
if ! command -v docker-compose &> /dev/null; then
    echo "❌ Docker Compose is not installed. Please install Docker Compose first."
    exit 1
fi

# Create necessary directories
echo "📁 Creating directories..."
mkdir -p uploads
mkdir -p logs
mkdir -p streaming-server/hls
mkdir -p streaming-server/recordings
mkdir -p ssl

# Copy environment files
echo "🔧 Setting up environment files..."
cp .env.example .env
cp frontend/.env.example frontend/.env
cp backend/.env.example backend/.env

# Generate JWT secret
JWT_SECRET=$(openssl rand -base64 32)
sed -i "s/your-super-secret-jwt-key-change-this-in-production/$JWT_SECRET/g" .env

echo "📦 Building and starting services..."
docker-compose up -d --build

echo "⏳ Waiting for services to start..."
sleep 30

echo "🗄️ Running database migrations..."
docker-compose exec backend npm run migrate

echo "🌱 Seeding database..."
docker-compose exec backend npm run seed

echo "✅ Setup complete!"
echo ""
echo "🌐 Frontend: http://localhost"
echo "🔧 Backend API: http://localhost:3000"
echo "📊 Grafana: http://localhost:3001 (admin/admin)"
echo "📈 Prometheus: http://localhost:9090"
echo "🎥 RTMP Stream: rtmp://localhost:1935/live"
echo "📺 HLS Playback: http://localhost:8080/hls"
echo ""
echo "📖 Check the documentation in /docs for more information."
```

### Development Workflow

#### 1. Initial Setup
```bash
git clone <repository>
cd sports-streaming-platform
chmod +x scripts/setup.sh
./scripts/setup.sh
```

#### 2. Development Commands
```bash
# Start development environment
docker-compose -f docker-compose.dev.yml up

# Frontend development
cd frontend
npm run dev

# Backend development
cd backend
npm run dev

# Run tests
npm test

# Database operations
npm run migrate
npm run seed
```

#### 3. Production Deployment
```bash
# Build production images
docker-compose build

# Deploy to production
./scripts/deploy.sh

# Monitor logs
docker-compose logs -f

# Backup database
./scripts/backup.sh
```

This project structure provides a solid foundation for building a sports streaming platform similar to JalaLive, with proper separation of concerns, scalability considerations, and development best practices.