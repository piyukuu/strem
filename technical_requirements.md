# Technical Requirements & Implementation Guide
## Untuk Membuat Website Streaming Olahraga Seperti JalaLive

### 1. CORE REQUIREMENTS

#### 1.1 Frontend Requirements
```javascript
// Package.json dependencies yang diperlukan
{
  "dependencies": {
    "vue": "^3.3.0",
    "vue-router": "^4.2.0",
    "pinia": "^2.1.0",
    "element-plus": "^2.3.0",
    "@element-plus/icons-vue": "^2.1.0",
    "socket.io-client": "^4.7.0",
    "hls.js": "^1.4.0",
    "video.js": "^8.0.0",
    "axios": "^1.4.0"
  },
  "devDependencies": {
    "vite": "^4.4.0",
    "@vitejs/plugin-vue": "^4.2.0",
    "typescript": "^5.1.0",
    "sass": "^1.63.0"
  }
}
```

#### 1.2 Backend Requirements (Node.js)
```javascript
// Package.json untuk backend
{
  "dependencies": {
    "express": "^4.18.0",
    "socket.io": "^4.7.0",
    "prisma": "^5.0.0",
    "@prisma/client": "^5.0.0",
    "jsonwebtoken": "^9.0.0",
    "bcryptjs": "^2.4.3",
    "multer": "^1.4.5",
    "cors": "^2.8.5",
    "helmet": "^7.0.0",
    "rate-limiter-flexible": "^2.4.0",
    "redis": "^4.6.0",
    "nodemailer": "^6.9.0",
    "twilio": "^4.14.0"
  }
}
```

### 2. DATABASE SCHEMA

#### 2.1 PostgreSQL Schema
```sql
-- Users table
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    phone VARCHAR(20),
    avatar_url VARCHAR(255),
    role VARCHAR(20) DEFAULT 'user',
    is_verified BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Streaming channels
CREATE TABLE channels (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    stream_url VARCHAR(255),
    thumbnail_url VARCHAR(255),
    category VARCHAR(50),
    is_live BOOLEAN DEFAULT false,
    viewer_count INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Live matches/events
CREATE TABLE matches (
    id SERIAL PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    home_team VARCHAR(100),
    away_team VARCHAR(100),
    sport_type VARCHAR(50),
    start_time TIMESTAMP,
    end_time TIMESTAMP,
    channel_id INTEGER REFERENCES channels(id),
    status VARCHAR(20) DEFAULT 'scheduled'
);

-- Chat messages
CREATE TABLE chat_messages (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    channel_id INTEGER REFERENCES channels(id),
    message TEXT NOT NULL,
    message_type VARCHAR(20) DEFAULT 'text',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Chat rooms
CREATE TABLE chat_rooms (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    channel_id INTEGER REFERENCES channels(id),
    max_users INTEGER DEFAULT 1000,
    is_active BOOLEAN DEFAULT true
);
```

### 3. API ENDPOINTS STRUCTURE

#### 3.1 Authentication APIs
```javascript
// Auth routes
POST /api/auth/register
POST /api/auth/login
POST /api/auth/logout
POST /api/auth/verify-sms
POST /api/auth/refresh-token
GET  /api/auth/profile
PUT  /api/auth/profile
```

#### 3.2 Streaming APIs
```javascript
// Streaming routes
GET    /api/channels
GET    /api/channels/:id
POST   /api/channels (admin only)
PUT    /api/channels/:id (admin only)
DELETE /api/channels/:id (admin only)
GET    /api/channels/:id/stream-url
POST   /api/channels/:id/start-stream
POST   /api/channels/:id/stop-stream
```

#### 3.3 Match/Event APIs
```javascript
// Match routes
GET    /api/matches
GET    /api/matches/:id
POST   /api/matches (admin only)
PUT    /api/matches/:id (admin only)
GET    /api/matches/live
GET    /api/matches/upcoming
```

#### 3.4 Chat APIs
```javascript
// Chat routes
GET    /api/chat/rooms/:channelId
POST   /api/chat/rooms/:channelId/join
POST   /api/chat/rooms/:channelId/leave
GET    /api/chat/messages/:roomId
POST   /api/chat/messages/:roomId
DELETE /api/chat/messages/:messageId (admin/moderator)
```

### 4. WEBSOCKET EVENTS

#### 4.1 Chat Events
```javascript
// Client to Server events
socket.emit('join_room', { roomId, userId });
socket.emit('leave_room', { roomId, userId });
socket.emit('send_message', { roomId, message, userId });
socket.emit('typing', { roomId, userId });

// Server to Client events
socket.on('user_joined', { user, roomId });
socket.on('user_left', { userId, roomId });
socket.on('new_message', { message, user, timestamp });
socket.on('user_typing', { userId, isTyping });
socket.on('room_stats', { userCount, roomId });
```

#### 4.2 Streaming Events
```javascript
// Streaming events
socket.emit('join_stream', { channelId, userId });
socket.emit('leave_stream', { channelId, userId });

socket.on('stream_started', { channelId, streamUrl });
socket.on('stream_ended', { channelId });
socket.on('viewer_count_update', { channelId, count });
```

### 5. STREAMING IMPLEMENTATION

#### 5.1 HLS Streaming Setup
```javascript
// Frontend - Video player component
<template>
  <div class="video-player">
    <video
      ref="videoElement"
      class="video-js vjs-default-skin"
      controls
      preload="auto"
      data-setup="{}"
    >
      <p class="vjs-no-js">
        To view this video please enable JavaScript, and consider upgrading to a web browser that
        <a href="https://videojs.com/html5-video-support/" target="_blank">supports HTML5 video</a>.
      </p>
    </video>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import videojs from 'video.js'
import 'video.js/dist/video-js.css'

const props = defineProps({
  streamUrl: String,
  autoplay: Boolean
})

const videoElement = ref(null)
let player = null

onMounted(() => {
  player = videojs(videoElement.value, {
    fluid: true,
    responsive: true,
    autoplay: props.autoplay,
    sources: [{
      src: props.streamUrl,
      type: 'application/x-mpegURL'
    }]
  })
})

onUnmounted(() => {
  if (player) {
    player.dispose()
  }
})
</script>
```

#### 5.2 Backend Streaming Handler
```javascript
// Express route untuk streaming
const express = require('express');
const router = express.Router();

// Get stream URL
router.get('/channels/:id/stream', async (req, res) => {
  try {
    const { id } = req.params;
    const channel = await prisma.channel.findUnique({
      where: { id: parseInt(id) }
    });
    
    if (!channel || !channel.is_live) {
      return res.status(404).json({ error: 'Stream not found or offline' });
    }
    
    // Return HLS playlist URL
    res.json({
      streamUrl: channel.stream_url,
      isLive: channel.is_live,
      viewerCount: channel.viewer_count
    });
  } catch (error) {
    res.status(500).json({ error: 'Internal server error' });
  }
});
```

### 6. CHAT SYSTEM IMPLEMENTATION

#### 6.1 Frontend Chat Component
```vue
<template>
  <div class="chat-container">
    <div class="chat-header">
      <h3>Live Chat</h3>
      <span class="user-count">{{ userCount }} users</span>
    </div>
    
    <div class="chat-messages" ref="messagesContainer">
      <div 
        v-for="message in messages" 
        :key="message.id"
        class="message"
        :class="{ 'own-message': message.userId === currentUserId }"
      >
        <div class="message-header">
          <img :src="message.user.avatar" class="avatar" />
          <span class="username">{{ message.user.username }}</span>
          <span class="timestamp">{{ formatTime(message.timestamp) }}</span>
        </div>
        <div class="message-content">{{ message.content }}</div>
      </div>
    </div>
    
    <div class="chat-input">
      <input 
        v-model="newMessage"
        @keyup.enter="sendMessage"
        placeholder="Type a message..."
        :disabled="!isConnected"
      />
      <button @click="sendMessage" :disabled="!isConnected">Send</button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, nextTick } from 'vue'
import { io } from 'socket.io-client'

const props = defineProps({
  channelId: Number,
  currentUserId: Number
})

const socket = ref(null)
const messages = ref([])
const newMessage = ref('')
const userCount = ref(0)
const isConnected = ref(false)
const messagesContainer = ref(null)

onMounted(() => {
  // Initialize socket connection
  socket.value = io(process.env.VUE_APP_SOCKET_URL)
  
  socket.value.on('connect', () => {
    isConnected.value = true
    socket.value.emit('join_room', { 
      roomId: props.channelId, 
      userId: props.currentUserId 
    })
  })
  
  socket.value.on('new_message', (message) => {
    messages.value.push(message)
    scrollToBottom()
  })
  
  socket.value.on('room_stats', (stats) => {
    userCount.value = stats.userCount
  })
})

const sendMessage = () => {
  if (newMessage.value.trim() && isConnected.value) {
    socket.value.emit('send_message', {
      roomId: props.channelId,
      message: newMessage.value,
      userId: props.currentUserId
    })
    newMessage.value = ''
  }
}

const scrollToBottom = async () => {
  await nextTick()
  if (messagesContainer.value) {
    messagesContainer.value.scrollTop = messagesContainer.value.scrollHeight
  }
}

onUnmounted(() => {
  if (socket.value) {
    socket.value.emit('leave_room', { 
      roomId: props.channelId, 
      userId: props.currentUserId 
    })
    socket.value.disconnect()
  }
})
</script>
```

#### 6.2 Backend Socket Handler
```javascript
// Socket.io server setup
const { Server } = require('socket.io');
const jwt = require('jsonwebtoken');

const setupSocket = (server) => {
  const io = new Server(server, {
    cors: {
      origin: process.env.FRONTEND_URL,
      methods: ["GET", "POST"]
    }
  });
  
  // Authentication middleware
  io.use((socket, next) => {
    const token = socket.handshake.auth.token;
    try {
      const decoded = jwt.verify(token, process.env.JWT_SECRET);
      socket.userId = decoded.userId;
      next();
    } catch (err) {
      next(new Error('Authentication error'));
    }
  });
  
  io.on('connection', (socket) => {
    console.log('User connected:', socket.userId);
    
    socket.on('join_room', async ({ roomId, userId }) => {
      socket.join(`room_${roomId}`);
      
      // Update room stats
      const roomSize = io.sockets.adapter.rooms.get(`room_${roomId}`)?.size || 0;
      io.to(`room_${roomId}`).emit('room_stats', { 
        userCount: roomSize, 
        roomId 
      });
    });
    
    socket.on('send_message', async ({ roomId, message, userId }) => {
      try {
        // Save message to database
        const savedMessage = await prisma.chatMessage.create({
          data: {
            userId,
            channelId: roomId,
            message,
            messageType: 'text'
          },
          include: {
            user: {
              select: {
                username: true,
                avatar_url: true
              }
            }
          }
        });
        
        // Broadcast to room
        io.to(`room_${roomId}`).emit('new_message', {
          id: savedMessage.id,
          content: savedMessage.message,
          userId: savedMessage.userId,
          user: savedMessage.user,
          timestamp: savedMessage.created_at
        });
      } catch (error) {
        socket.emit('error', { message: 'Failed to send message' });
      }
    });
    
    socket.on('disconnect', () => {
      console.log('User disconnected:', socket.userId);
    });
  });
  
  return io;
};

module.exports = setupSocket;
```

### 7. DEPLOYMENT CONFIGURATION

#### 7.1 Docker Configuration
```dockerfile
# Frontend Dockerfile
FROM node:18-alpine as build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

```dockerfile
# Backend Dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

#### 7.2 Docker Compose
```yaml
version: '3.8'
services:
  frontend:
    build: ./frontend
    ports:
      - "80:80"
    depends_on:
      - backend
  
  backend:
    build: ./backend
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://user:password@postgres:5432/sportsstream
      - REDIS_URL=redis://redis:6379
      - JWT_SECRET=your-secret-key
    depends_on:
      - postgres
      - redis
  
  postgres:
    image: postgres:15
    environment:
      - POSTGRES_DB=sportsstream
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=password
    volumes:
      - postgres_data:/var/lib/postgresql/data
  
  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data

volumes:
  postgres_data:
  redis_data:
```

### 8. NGINX CONFIGURATION

```nginx
# nginx.conf untuk frontend
events {
    worker_connections 1024;
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;
    
    upstream backend {
        server backend:3000;
    }
    
    server {
        listen 80;
        server_name localhost;
        
        # Frontend static files
        location / {
            root /usr/share/nginx/html;
            try_files $uri $uri/ /index.html;
        }
        
        # API proxy
        location /api/ {
            proxy_pass http://backend;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_cache_bypass $http_upgrade;
        }
        
        # Socket.io proxy
        location /socket.io/ {
            proxy_pass http://backend;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

### 9. ENVIRONMENT VARIABLES

#### 9.1 Frontend (.env)
```env
VUE_APP_API_URL=https://api.yoursite.com
VUE_APP_SOCKET_URL=https://api.yoursite.com
VUE_APP_STREAM_BASE_URL=https://stream.yoursite.com
```

#### 9.2 Backend (.env)
```env
NODE_ENV=production
PORT=3000
DATABASE_URL=postgresql://user:password@localhost:5432/sportsstream
REDIS_URL=redis://localhost:6379
JWT_SECRET=your-super-secret-jwt-key
JWT_EXPIRES_IN=7d
CORS_ORIGIN=https://yoursite.com
TWILIO_ACCOUNT_SID=your-twilio-sid
TWILIO_AUTH_TOKEN=your-twilio-token
AWS_ACCESS_KEY_ID=your-aws-key
AWS_SECRET_ACCESS_KEY=your-aws-secret
AWS_S3_BUCKET=your-s3-bucket
```

Dokumentasi ini memberikan blueprint lengkap untuk mengimplementasikan website streaming olahraga yang mirip dengan JalaLive. Setiap komponen dapat dikembangkan secara bertahap sesuai prioritas fitur.