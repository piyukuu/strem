# ⚡ Quick Start Guide - Mulai Development Hari Ini!

> Panduan praktis untuk mulai development website streaming olahraga dalam 1 hari

---

## 🎯 Langkah 1: Setup Environment (30 menit)

### Install Prerequisites

```bash
# Node.js & npm (Frontend & Backend)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Verify
node --version  # v18.x.x
npm --version   # 9.x.x

# PostgreSQL
sudo apt-get install postgresql postgresql-contrib

# Redis
sudo apt-get install redis-server

# FFmpeg (untuk streaming)
sudo apt-get install ffmpeg

# Git
sudo apt-get install git
```

---

## 🎯 Langkah 2: Initialize Frontend (20 menit)

```bash
# Create Vue 3 project
npm create vite@latest sports-streaming-frontend -- --template vue

cd sports-streaming-frontend

# Install dependencies
npm install vue-router@4 pinia axios socket.io-client
npm install video.js dayjs @vueuse/core lodash-es
npm install element-plus @element-plus/icons-vue

# Install dev dependencies
npm install -D sass

# Create folder structure
mkdir -p src/{components,views,stores,api,utils,assets}
mkdir -p src/components/{common,video,chat,match,host}

# Run development server
npm run dev
```

### Create Basic Structure

**src/main.js**
```javascript
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import router from './router'
import ElementPlus from 'element-plus'
import 'element-plus/dist/index.css'
import App from './App.vue'

const app = createApp(App)
app.use(createPinia())
app.use(router)
app.use(ElementPlus)
app.mount('#app')
```

**src/router/index.js**
```javascript
import { createRouter, createWebHistory } from 'vue-router'

const routes = [
  {
    path: '/',
    name: 'home',
    component: () => import('../views/Home.vue')
  },
  {
    path: '/live',
    name: 'live',
    component: () => import('../views/Live.vue')
  },
  {
    path: '/matches',
    name: 'matches',
    component: () => import('../views/Matches.vue')
  },
  {
    path: '/login',
    name: 'login',
    component: () => import('../views/Login.vue')
  }
]

const router = createRouter({
  history: createWebHistory(),
  routes
})

export default router
```

---

## 🎯 Langkah 3: Initialize Backend (20 menit)

### Option A: Node.js + Express

```bash
# Create backend project
mkdir sports-streaming-backend
cd sports-streaming-backend

npm init -y

# Install dependencies
npm install express cors dotenv
npm install socket.io jsonwebtoken bcryptjs
npm install pg redis
npm install multer axios

# Install dev dependencies
npm install -D nodemon

# Create folder structure
mkdir -p src/{controllers,models,routes,middleware,services,utils}
```

**src/index.js**
```javascript
const express = require('express');
const cors = require('cors');
const http = require('http');
const socketIo = require('socket.io');
require('dotenv').config();

const app = express();
const server = http.createServer(app);
const io = socketIo(server, {
  cors: {
    origin: process.env.FRONTEND_URL || 'http://localhost:5173',
    credentials: true
  }
});

// Middleware
app.use(cors());
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Routes
app.get('/api/health', (req, res) => {
  res.json({ status: 'ok', message: 'Server is running' });
});

// Socket.io
io.on('connection', (socket) => {
  console.log('User connected:', socket.id);
  
  socket.on('disconnect', () => {
    console.log('User disconnected:', socket.id);
  });
});

// Start server
const PORT = process.env.PORT || 8000;
server.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

**.env**
```bash
PORT=8000
NODE_ENV=development
DATABASE_URL=postgresql://user:password@localhost:5432/sportsdb
REDIS_URL=redis://localhost:6379
JWT_SECRET=your-super-secret-key-change-this-in-production
FRONTEND_URL=http://localhost:5173
```

**package.json** (tambahkan script)
```json
{
  "scripts": {
    "start": "node src/index.js",
    "dev": "nodemon src/index.js"
  }
}
```

### Option B: Laravel

```bash
# Install Laravel
composer create-project laravel/laravel sports-streaming-backend

cd sports-streaming-backend

# Install additional packages
composer require laravel/sanctum
composer require predis/predis

# Setup database
php artisan migrate

# Run server
php artisan serve
```

---

## 🎯 Langkah 4: Setup Database (15 menit)

```bash
# Login to PostgreSQL
sudo -u postgres psql

# Create database and user
CREATE DATABASE sportsdb;
CREATE USER dbuser WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE sportsdb TO dbuser;
\q
```

### Create Basic Tables

**migrations/001_create_users.sql**
```sql
CREATE TABLE users (
    uid BIGSERIAL PRIMARY KEY,
    fname VARCHAR(100) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    nickname VARCHAR(100),
    avatar_url VARCHAR(500),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**migrations/002_create_streams.sql**
```sql
CREATE TABLE live_streams (
    stream_id BIGSERIAL PRIMARY KEY,
    host_id BIGINT REFERENCES users(uid),
    title VARCHAR(500) NOT NULL,
    stream_key VARCHAR(100) UNIQUE NOT NULL,
    stream_url VARCHAR(500),
    viewer_count INTEGER DEFAULT 0,
    status VARCHAR(20) DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**migrations/003_create_matches.sql**
```sql
CREATE TABLE matches (
    match_id BIGSERIAL PRIMARY KEY,
    home_team VARCHAR(200) NOT NULL,
    away_team VARCHAR(200) NOT NULL,
    sport_type VARCHAR(50) NOT NULL,
    match_date DATE NOT NULL,
    match_time TIME NOT NULL,
    status VARCHAR(20) DEFAULT 'scheduled',
    home_score INTEGER DEFAULT 0,
    away_score INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Run migrations:
```bash
psql -U dbuser -d sportsdb -f migrations/001_create_users.sql
psql -U dbuser -d sportsdb -f migrations/002_create_streams.sql
psql -U dbuser -d sportsdb -f migrations/003_create_matches.sql
```

---

## 🎯 Langkah 5: Setup Docker (Optional, 10 menit)

**docker-compose.yml**
```yaml
version: '3.8'

services:
  postgres:
    image: postgres:16-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: sportsdb
      POSTGRES_USER: dbuser
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  backend:
    build: ./sports-streaming-backend
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://dbuser:password@postgres:5432/sportsdb
      - REDIS_URL=redis://redis:6379
    depends_on:
      - postgres
      - redis

  frontend:
    build: ./sports-streaming-frontend
    ports:
      - "5173:5173"
    depends_on:
      - backend

volumes:
  postgres_data:
```

Run:
```bash
docker-compose up -d
```

---

## 🎯 Langkah 6: Implement First Features (2-3 jam)

### 6.1 Authentication API (Backend)

**src/routes/auth.js**
```javascript
const express = require('express');
const router = express.Router();
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');
const { Pool } = require('pg');

const pool = new Pool({
  connectionString: process.env.DATABASE_URL
});

// Register
router.post('/register', async (req, res) => {
  try {
    const { fname, email, password, nickname } = req.body;
    
    // Hash password
    const password_hash = await bcrypt.hash(password, 10);
    
    // Insert user
    const result = await pool.query(
      'INSERT INTO users (fname, email, password_hash, nickname) VALUES ($1, $2, $3, $4) RETURNING uid, fname, email, nickname',
      [fname, email, password_hash, nickname]
    );
    
    const user = result.rows[0];
    
    // Generate token
    const token = jwt.sign({ userId: user.uid }, process.env.JWT_SECRET, {
      expiresIn: '7d'
    });
    
    res.json({
      ret: 0,
      user,
      token
    });
  } catch (error) {
    console.error(error);
    res.status(500).json({ ret: 1, message: error.message });
  }
});

// Login
router.post('/login', async (req, res) => {
  try {
    const { username, password } = req.body;
    
    // Find user
    const result = await pool.query(
      'SELECT * FROM users WHERE fname = $1 OR email = $1',
      [username]
    );
    
    if (result.rows.length === 0) {
      return res.status(401).json({ ret: 1, message: 'Invalid credentials' });
    }
    
    const user = result.rows[0];
    
    // Verify password
    const isValid = await bcrypt.compare(password, user.password_hash);
    if (!isValid) {
      return res.status(401).json({ ret: 1, message: 'Invalid credentials' });
    }
    
    // Generate token
    const token = jwt.sign({ userId: user.uid }, process.env.JWT_SECRET, {
      expiresIn: '7d'
    });
    
    res.json({
      ret: 0,
      user: {
        uid: user.uid,
        fname: user.fname,
        email: user.email,
        nickname: user.nickname,
        avatar_url: user.avatar_url
      },
      token
    });
  } catch (error) {
    console.error(error);
    res.status(500).json({ ret: 1, message: error.message });
  }
});

module.exports = router;
```

Add to **src/index.js**:
```javascript
const authRoutes = require('./routes/auth');
app.use('/api/auth', authRoutes);
```

---

### 6.2 Authentication Store (Frontend)

**src/stores/user.js**
```javascript
import { defineStore } from 'pinia'
import axios from 'axios'

export const useUserStore = defineStore('user', {
  state: () => ({
    user: null,
    token: localStorage.getItem('token') || null
  }),
  
  getters: {
    isAuthenticated: (state) => !!state.token,
    isGuest: (state) => !state.user
  },
  
  actions: {
    async register(userData) {
      try {
        const response = await axios.post('/api/auth/register', userData)
        this.user = response.data.user
        this.token = response.data.token
        localStorage.setItem('token', this.token)
        return response.data
      } catch (error) {
        throw error
      }
    },
    
    async login(credentials) {
      try {
        const response = await axios.post('/api/auth/login', credentials)
        this.user = response.data.user
        this.token = response.data.token
        localStorage.setItem('token', this.token)
        return response.data
      } catch (error) {
        throw error
      }
    },
    
    logout() {
      this.user = null
      this.token = null
      localStorage.removeItem('token')
    }
  }
})
```

---

### 6.3 Login Page (Frontend)

**src/views/Login.vue**
```vue
<template>
  <div class="login-page">
    <div class="login-container">
      <h1>Login</h1>
      <el-form :model="form" @submit.prevent="handleLogin">
        <el-form-item label="Username or Email">
          <el-input v-model="form.username" placeholder="Enter username or email" />
        </el-form-item>
        <el-form-item label="Password">
          <el-input v-model="form.password" type="password" placeholder="Enter password" />
        </el-form-item>
        <el-form-item>
          <el-button type="primary" native-type="submit" :loading="loading" block>
            Login
          </el-button>
        </el-form-item>
      </el-form>
      <p>Don't have an account? <router-link to="/register">Register</router-link></p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { useUserStore } from '@/stores/user'
import { ElMessage } from 'element-plus'

const router = useRouter()
const userStore = useUserStore()

const form = ref({
  username: '',
  password: ''
})

const loading = ref(false)

const handleLogin = async () => {
  loading.value = true
  try {
    await userStore.login(form.value)
    ElMessage.success('Login successful!')
    router.push('/')
  } catch (error) {
    ElMessage.error('Login failed: ' + error.message)
  } finally {
    loading.value = false
  }
}
</script>

<style scoped lang="scss">
.login-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.login-container {
  background: white;
  padding: 40px;
  border-radius: 12px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.1);
  width: 100%;
  max-width: 400px;

  h1 {
    text-align: center;
    margin-bottom: 30px;
    color: #333;
  }

  a {
    color: #667eea;
    text-decoration: none;

    &:hover {
      text-decoration: underline;
    }
  }
}
</style>
```

---

## 🎯 Langkah 7: Test Everything (10 menit)

### Test Backend
```bash
# Terminal 1 - Run backend
cd sports-streaming-backend
npm run dev

# Terminal 2 - Test API
curl http://localhost:8000/api/health

# Test register
curl -X POST http://localhost:8000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"fname":"testuser","email":"test@example.com","password":"password123","nickname":"Test User"}'
```

### Test Frontend
```bash
# Terminal 3 - Run frontend
cd sports-streaming-frontend
npm run dev

# Open browser: http://localhost:5173
```

---

## 🎯 Langkah 8: Next Steps

### Hari 2-3: Basic Features
- [ ] Create home page with stream grid
- [ ] Implement match listing
- [ ] Basic video player
- [ ] Simple chat component

### Week 2: Core Features
- [ ] WebSocket chat
- [ ] Stream management
- [ ] User profiles
- [ ] Follow system

### Week 3-4: Advanced
- [ ] Streaming infrastructure
- [ ] Admin panel
- [ ] Search functionality
- [ ] Notifications

---

## 📚 Useful Commands

### Development
```bash
# Frontend
npm run dev          # Start dev server
npm run build        # Build for production
npm run preview      # Preview production build

# Backend
npm run dev          # Start with nodemon
npm start            # Start production

# Database
psql -U dbuser -d sportsdb  # Connect to DB
```

### Git Workflow
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

### Docker
```bash
docker-compose up -d          # Start all services
docker-compose down           # Stop all services
docker-compose logs -f        # View logs
docker-compose ps             # List services
```

---

## 🐛 Common Issues & Solutions

### Issue 1: Port already in use
```bash
# Find process using port
lsof -i :8000

# Kill process
kill -9 <PID>
```

### Issue 2: Database connection error
```bash
# Check PostgreSQL status
sudo systemctl status postgresql

# Restart PostgreSQL
sudo systemctl restart postgresql
```

### Issue 3: CORS error
Add to backend:
```javascript
app.use(cors({
  origin: 'http://localhost:5173',
  credentials: true
}));
```

---

## ✅ Checklist

### Setup Complete ✓
- [ ] Node.js installed
- [ ] PostgreSQL installed
- [ ] Redis installed
- [ ] Frontend initialized
- [ ] Backend initialized
- [ ] Database created
- [ ] First migration run
- [ ] Auth API working
- [ ] Login page working
- [ ] Can register & login

### Ready for Development! 🚀

---

## 📖 What's Next?

Read the other guides:
1. [ANALISIS_LENGKAP.md](./ANALISIS_LENGKAP.md) - Full analysis
2. [API_ENDPOINTS_REFERENCE.md](./API_ENDPOINTS_REFERENCE.md) - All API specs
3. [FRONTEND_COMPONENTS_GUIDE.md](./FRONTEND_COMPONENTS_GUIDE.md) - Copy-paste components
4. [STREAMING_SETUP_GUIDE.md](./STREAMING_SETUP_GUIDE.md) - Video infrastructure

---

**Selamat coding! 🎉**

*You're now ready to build the next big sports streaming platform!*
