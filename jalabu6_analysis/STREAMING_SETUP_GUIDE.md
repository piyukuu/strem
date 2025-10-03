# 🎥 Complete Streaming Setup Guide

## 📋 Panduan Lengkap Setup Video Streaming Infrastructure

Panduan ini mencakup semua yang Anda butuhkan untuk setup infrastruktur streaming video untuk platform seperti JalaLive.

---

## 🏗️ ARCHITECTURE OVERVIEW

```
┌─────────────┐
│   Streamer  │ (OBS/Browser)
└──────┬──────┘
       │ RTMP
       ▼
┌─────────────────┐
│  RTMP Server    │ (nginx-rtmp)
│  Port 1935      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Transcoder    │ (FFmpeg)
│  Multiple       │
│  Qualities      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   HLS Server    │ (nginx)
│   .m3u8 + .ts   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│      CDN        │ (Cloudflare/AWS)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Viewers      │ (Browser/App)
└─────────────────┘
```

---

## 🔧 OPTION 1: Self-Hosted with Nginx RTMP

### 1. Install Nginx with RTMP Module

#### Ubuntu/Debian:
```bash
sudo apt-get update
sudo apt-get install build-essential libpcre3 libpcre3-dev libssl-dev zlib1g-dev

# Download nginx and rtmp module
cd /tmp
wget http://nginx.org/download/nginx-1.24.0.tar.gz
git clone https://github.com/arut/nginx-rtmp-module.git

# Extract and compile
tar -xzf nginx-1.24.0.tar.gz
cd nginx-1.24.0

./configure \
    --with-http_ssl_module \
    --with-http_v2_module \
    --add-module=../nginx-rtmp-module

make
sudo make install
```

---

### 2. Nginx RTMP Configuration

Create `/usr/local/nginx/conf/nginx.conf`:

```nginx
worker_processes auto;
events {
    worker_connections 1024;
}

# RTMP Configuration
rtmp {
    server {
        listen 1935;
        chunk_size 4096;
        
        # Application for live streaming
        application live {
            live on;
            record off;
            
            # Enable HLS
            hls on;
            hls_path /tmp/hls;
            hls_fragment 3;
            hls_playlist_length 60;
            
            # Multiple quality variants
            hls_variant _low BANDWIDTH=500000;
            hls_variant _mid BANDWIDTH=1500000;
            hls_variant _high BANDWIDTH=3000000;
            
            # Authentication
            on_publish http://localhost:8000/api/stream/auth;
            on_publish_done http://localhost:8000/api/stream/done;
            
            # Recording
            # record all;
            # record_path /var/recordings;
            # record_suffix _%Y%m%d_%H%M%S.flv;
            
            # Notifications
            on_play http://localhost:8000/api/stream/play;
            on_done http://localhost:8000/api/stream/stop;
            
            # Allow only from specific IPs (optional)
            # allow publish 127.0.0.1;
            # deny publish all;
        }
        
        # Application for VOD
        application vod {
            play /var/videos;
        }
    }
}

# HTTP Configuration
http {
    include mime.types;
    default_type application/octet-stream;
    
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    
    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
    
    # Logging
    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;
    
    server {
        listen 8080;
        server_name localhost;
        
        # CORS headers
        add_header Access-Control-Allow-Origin * always;
        add_header Access-Control-Allow-Methods "GET, POST, OPTIONS" always;
        add_header Access-Control-Allow-Headers "Content-Type" always;
        
        # Serve HLS streams
        location /hls {
            types {
                application/vnd.apple.mpegurl m3u8;
                video/mp2t ts;
            }
            root /tmp;
            add_header Cache-Control no-cache;
            
            # CORS
            add_header Access-Control-Allow-Origin * always;
        }
        
        # RTMP stats
        location /stat {
            rtmp_stat all;
            rtmp_stat_stylesheet stat.xsl;
        }
        
        location /stat.xsl {
            root /usr/local/nginx/html;
        }
        
        # API proxy
        location /api/ {
            proxy_pass http://localhost:8000/api/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
    }
}
```

---

### 3. FFmpeg Transcoding Script

Create `/usr/local/bin/transcode.sh`:

```bash
#!/bin/bash

INPUT_STREAM=$1
OUTPUT_DIR=$2
STREAM_NAME=$3

ffmpeg -i "$INPUT_STREAM" \
  -c:v libx264 -preset veryfast -tune zerolatency \
  -c:a aac -b:a 128k -ar 44100 \
  \
  -s 1920x1080 -b:v 3000k -maxrate 3200k -bufsize 6000k -g 60 -f hls \
  -hls_time 3 -hls_list_size 10 -hls_flags delete_segments \
  -hls_segment_filename "$OUTPUT_DIR/${STREAM_NAME}_1080p_%03d.ts" \
  "$OUTPUT_DIR/${STREAM_NAME}_1080p.m3u8" \
  \
  -s 1280x720 -b:v 1500k -maxrate 1650k -bufsize 3000k -g 60 -f hls \
  -hls_time 3 -hls_list_size 10 -hls_flags delete_segments \
  -hls_segment_filename "$OUTPUT_DIR/${STREAM_NAME}_720p_%03d.ts" \
  "$OUTPUT_DIR/${STREAM_NAME}_720p.m3u8" \
  \
  -s 854x480 -b:v 800k -maxrate 900k -bufsize 1600k -g 60 -f hls \
  -hls_time 3 -hls_list_size 10 -hls_flags delete_segments \
  -hls_segment_filename "$OUTPUT_DIR/${STREAM_NAME}_480p_%03d.ts" \
  "$OUTPUT_DIR/${STREAM_NAME}_480p.m3u8" \
  \
  -s 640x360 -b:v 400k -maxrate 450k -bufsize 800k -g 60 -f hls \
  -hls_time 3 -hls_list_size 10 -hls_flags delete_segments \
  -hls_segment_filename "$OUTPUT_DIR/${STREAM_NAME}_360p_%03d.ts" \
  "$OUTPUT_DIR/${STREAM_NAME}_360p.m3u8"

# Create master playlist
cat > "$OUTPUT_DIR/${STREAM_NAME}_master.m3u8" << EOF
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-STREAM-INF:BANDWIDTH=3000000,RESOLUTION=1920x1080
${STREAM_NAME}_1080p.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=1500000,RESOLUTION=1280x720
${STREAM_NAME}_720p.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=800000,RESOLUTION=854x480
${STREAM_NAME}_480p.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=400000,RESOLUTION=640x360
${STREAM_NAME}_360p.m3u8
EOF
```

Make it executable:
```bash
chmod +x /usr/local/bin/transcode.sh
```

---

## 🐳 OPTION 2: Docker Setup

### Docker Compose for Complete Stack

Create `docker-compose.streaming.yml`:

```yaml
version: '3.8'

services:
  # RTMP Server
  rtmp:
    image: alfg/nginx-rtmp
    ports:
      - "1935:1935"
      - "8080:8080"
    volumes:
      - ./nginx-rtmp.conf:/etc/nginx/nginx.conf
      - hls_data:/tmp/hls
      - recordings:/var/recordings
    restart: unless-stopped

  # FFmpeg Transcoder (Worker)
  transcoder:
    build:
      context: ./docker/transcoder
      dockerfile: Dockerfile
    volumes:
      - hls_data:/tmp/hls
    environment:
      - RTMP_URL=rtmp://rtmp:1935/live
      - OUTPUT_DIR=/tmp/hls
    depends_on:
      - rtmp
    restart: unless-stopped

  # HLS Server (Nginx for serving files)
  hls-server:
    image: nginx:alpine
    ports:
      - "8081:80"
    volumes:
      - hls_data:/usr/share/nginx/html/hls
      - ./nginx-hls.conf:/etc/nginx/conf.d/default.conf
    restart: unless-stopped

  # Redis for stream metadata
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    restart: unless-stopped

volumes:
  hls_data:
  recordings:
  redis_data:
```

---

### Transcoder Dockerfile

Create `docker/transcoder/Dockerfile`:

```dockerfile
FROM jrottenberg/ffmpeg:4.4-alpine

RUN apk add --no-cache bash curl

WORKDIR /app

COPY transcode.sh /app/
RUN chmod +x /app/transcode.sh

CMD ["tail", "-f", "/dev/null"]
```

---

## ☁️ OPTION 3: Cloud Services

### AWS MediaLive + MediaPackage

#### 1. Setup MediaPackage Channel
```javascript
// Using AWS SDK
import { MediaPackage } from '@aws-sdk/client-mediapackage';

const mediaPackage = new MediaPackage({ region: 'us-east-1' });

async function createChannel() {
  const channel = await mediaPackage.createChannel({
    Id: 'sports-live-channel',
    Description: 'Sports Live Streaming Channel'
  });

  const hlsOriginEndpoint = await mediaPackage.createOriginEndpoint({
    ChannelId: channel.Id,
    Id: 'hls-endpoint',
    HlsPackage: {
      SegmentDurationSeconds: 6,
      PlaylistWindowSeconds: 60,
      StreamSelection: {
        StreamOrder: 'ORIGINAL'
      }
    }
  });

  return {
    channelId: channel.Id,
    inputUrl: channel.HlsIngest.IngestEndpoints[0].Url,
    outputUrl: hlsOriginEndpoint.Url
  };
}
```

---

### Cloudflare Stream

#### Using Cloudflare Stream API

```javascript
// Upload video
async function uploadToCloudflareStream(file) {
  const formData = new FormData();
  formData.append('file', file);

  const response = await fetch(
    `https://api.cloudflare.com/client/v4/accounts/${ACCOUNT_ID}/stream`,
    {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${CF_API_TOKEN}`
      },
      body: formData
    }
  );

  return await response.json();
}

// Get stream URL
async function getStreamUrl(videoId) {
  const response = await fetch(
    `https://api.cloudflare.com/client/v4/accounts/${ACCOUNT_ID}/stream/${videoId}`,
    {
      headers: {
        'Authorization': `Bearer ${CF_API_TOKEN}`
      }
    }
  );

  const data = await response.json();
  return data.result.preview;
}

// Start live stream
async function createLiveInput() {
  const response = await fetch(
    `https://api.cloudflare.com/client/v4/accounts/${ACCOUNT_ID}/stream/live_inputs`,
    {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${CF_API_TOKEN}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        meta: { name: 'Sports Live Stream' },
        recording: { mode: 'automatic' }
      })
    }
  );

  return await response.json();
}
```

---

## 🔐 STREAM AUTHENTICATION

### Backend Authentication Endpoint

```javascript
// Express.js example
app.post('/api/stream/auth', async (req, res) => {
  const { name, addr, app, swfurl, flashver, tcurl } = req.body;
  
  // Extract stream key from name
  const streamKey = name;
  
  try {
    // Verify stream key in database
    const stream = await db.query(
      'SELECT * FROM live_streams WHERE stream_key = ? AND host_id = ?',
      [streamKey, getHostIdFromContext()]
    );
    
    if (!stream) {
      return res.status(403).send('Invalid stream key');
    }
    
    // Check if host is authorized
    const host = await db.query(
      'SELECT * FROM hosts WHERE host_id = ? AND status = ?',
      [stream.host_id, 'active']
    );
    
    if (!host) {
      return res.status(403).send('Host not authorized');
    }
    
    // Update stream status
    await db.query(
      'UPDATE live_streams SET status = ?, started_at = NOW() WHERE stream_id = ?',
      ['live', stream.stream_id]
    );
    
    // Notify viewers via WebSocket
    io.to(`stream:${stream.stream_id}`).emit('stream:started', {
      stream_id: stream.stream_id,
      status: 'live'
    });
    
    res.status(200).send('OK');
    
  } catch (error) {
    console.error('Stream auth error:', error);
    res.status(500).send('Internal server error');
  }
});

// Stream ended callback
app.post('/api/stream/done', async (req, res) => {
  const { name } = req.body;
  const streamKey = name;
  
  try {
    const stream = await db.query(
      'SELECT * FROM live_streams WHERE stream_key = ?',
      [streamKey]
    );
    
    if (stream) {
      await db.query(
        `UPDATE live_streams 
         SET status = ?, ended_at = NOW(), 
             duration_seconds = TIMESTAMPDIFF(SECOND, started_at, NOW())
         WHERE stream_id = ?`,
        ['ended', stream.stream_id]
      );
      
      // Notify viewers
      io.to(`stream:${stream.stream_id}`).emit('stream:ended', {
        stream_id: stream.stream_id
      });
    }
    
    res.status(200).send('OK');
    
  } catch (error) {
    console.error('Stream done error:', error);
    res.status(500).send('Internal server error');
  }
});
```

---

## 🎬 OBS STUDIO SETUP (For Streamers)

### OBS Configuration for Streaming

#### 1. Stream Settings
```
Settings > Stream
- Service: Custom
- Server: rtmp://your-domain.com:1935/live
- Stream Key: [Generated from your platform]
```

#### 2. Output Settings
```
Settings > Output
Mode: Advanced

Streaming:
- Encoder: x264 or NVENC (if available)
- Rate Control: CBR
- Bitrate: 3000-6000 Kbps (for 1080p)
- Keyframe Interval: 2 seconds
- Preset: veryfast
- Profile: main
- Tune: zerolatency
```

#### 3. Video Settings
```
Settings > Video
- Base Resolution: 1920x1080
- Output Resolution: 1920x1080 (or 1280x720)
- FPS: 30 or 60
```

#### 4. Audio Settings
```
Settings > Audio
- Sample Rate: 48 kHz
- Channels: Stereo
```

---

## 📱 WEBRTC FOR LOW LATENCY (Optional)

### Using MediaSoup for WebRTC

```javascript
// Server setup
const mediasoup = require('mediasoup');

let worker;
let router;

async function createWorker() {
  worker = await mediasoup.createWorker({
    rtcMinPort: 10000,
    rtcMaxPort: 10100,
    logLevel: 'warn',
    logTags: [
      'info',
      'ice',
      'dtls',
      'rtp',
      'srtp',
      'rtcp',
    ],
  });

  worker.on('died', error => {
    console.error('mediasoup worker died:', error);
    process.exit(1);
  });

  return worker;
}

async function createRouter() {
  router = await worker.createRouter({
    mediaCodecs: [
      {
        kind: 'audio',
        mimeType: 'audio/opus',
        clockRate: 48000,
        channels: 2,
      },
      {
        kind: 'video',
        mimeType: 'video/VP8',
        clockRate: 90000,
        parameters: {
          'x-google-start-bitrate': 1000,
        },
      },
    ],
  });

  return router;
}
```

---

## 🔧 ADAPTIVE BITRATE STREAMING (ABR)

### HLS Master Playlist Generator

```javascript
function generateMasterPlaylist(variants) {
  let playlist = '#EXTM3U\n#EXT-X-VERSION:3\n\n';

  variants.forEach(variant => {
    playlist += `#EXT-X-STREAM-INF:BANDWIDTH=${variant.bandwidth},RESOLUTION=${variant.resolution}\n`;
    playlist += `${variant.url}\n`;
  });

  return playlist;
}

// Usage
const variants = [
  {
    bandwidth: 3000000,
    resolution: '1920x1080',
    url: 'stream_1080p.m3u8'
  },
  {
    bandwidth: 1500000,
    resolution: '1280x720',
    url: 'stream_720p.m3u8'
  },
  {
    bandwidth: 800000,
    resolution: '854x480',
    url: 'stream_480p.m3u8'
  },
  {
    bandwidth: 400000,
    resolution: '640x360',
    url: 'stream_360p.m3u8'
  }
];

const masterPlaylist = generateMasterPlaylist(variants);
```

---

## 📊 MONITORING & ANALYTICS

### Stream Health Monitoring

```javascript
// Monitor script
const axios = require('axios');
const { WebSocket } = require('ws');

class StreamMonitor {
  constructor(streamUrl) {
    this.streamUrl = streamUrl;
    this.stats = {
      bitrate: 0,
      fps: 0,
      viewers: 0,
      latency: 0,
      health: 'unknown'
    };
  }

  async checkHealth() {
    try {
      const start = Date.now();
      const response = await axios.get(this.streamUrl, {
        timeout: 5000,
        validateStatus: () => true
      });
      const latency = Date.now() - start;

      if (response.status === 200) {
        this.stats.health = 'healthy';
        this.stats.latency = latency;
      } else {
        this.stats.health = 'unhealthy';
      }

      return this.stats;
    } catch (error) {
      this.stats.health = 'error';
      return this.stats;
    }
  }

  async getBitrate() {
    // Parse HLS playlist and calculate bitrate
    try {
      const response = await axios.get(this.streamUrl);
      const playlist = response.data;
      
      // Extract bandwidth from playlist
      const match = playlist.match(/BANDWIDTH=(\d+)/);
      if (match) {
        this.stats.bitrate = parseInt(match[1]);
      }

      return this.stats.bitrate;
    } catch (error) {
      return 0;
    }
  }

  startMonitoring(interval = 5000) {
    setInterval(async () => {
      await this.checkHealth();
      await this.getBitrate();
      
      console.log('Stream Stats:', this.stats);
      
      // Send to analytics server
      await this.sendStats();
    }, interval);
  }

  async sendStats() {
    try {
      await axios.post('/api/analytics/stream-stats', {
        stream_url: this.streamUrl,
        stats: this.stats,
        timestamp: new Date()
      });
    } catch (error) {
      console.error('Failed to send stats:', error);
    }
  }
}

// Usage
const monitor = new StreamMonitor('https://cdn.example.com/stream/live.m3u8');
monitor.startMonitoring();
```

---

## 🚀 DEPLOYMENT CHECKLIST

### Infrastructure Setup
- [ ] RTMP server configured and running
- [ ] FFmpeg installed and transcoding working
- [ ] HLS output directory configured
- [ ] Nginx serving HLS files correctly
- [ ] CDN configured (Cloudflare/AWS CloudFront)
- [ ] SSL certificates installed
- [ ] Firewall rules configured (1935, 8080, 443)

### Authentication & Security
- [ ] Stream key generation system
- [ ] Authentication endpoint working
- [ ] Rate limiting on RTMP connections
- [ ] IP whitelist/blacklist (if needed)
- [ ] DDoS protection enabled

### Monitoring
- [ ] Stream health monitoring
- [ ] Viewer count tracking
- [ ] Bandwidth usage monitoring
- [ ] Error logging configured
- [ ] Alerts for stream failures

### Performance
- [ ] Multiple quality variants working
- [ ] ABR (Adaptive Bitrate) functioning
- [ ] CDN caching configured correctly
- [ ] Low latency mode tested
- [ ] Load testing completed

---

## 💰 COST ESTIMATION

### Self-Hosted (Monthly)
```
VPS (8GB RAM, 4 CPU): $40-80
Storage (500GB): $10-20
Bandwidth (5TB): $50-100
Total: ~$100-200/month
```

### AWS MediaLive (Monthly)
```
MediaLive (HD, 10 hours/day): $500-1000
MediaPackage (5TB): $200-400
CloudFront CDN (5TB): $400-600
Total: ~$1,100-2,000/month
```

### Cloudflare Stream (Monthly)
```
Storage (1000 minutes): $5
Streaming (100,000 minutes delivered): $1
Total: ~$6/month (+ $5 per 1000 minutes stored)
```

---

## 📚 USEFUL RESOURCES

### Documentation
- nginx-rtmp Module: https://github.com/arut/nginx-rtmp-module
- FFmpeg Documentation: https://ffmpeg.org/documentation.html
- HLS Spec: https://datatracker.ietf.org/doc/html/rfc8216
- Video.js Player: https://docs.videojs.com/

### Tools
- OBS Studio: https://obsproject.com/
- VLC Media Player (for testing): https://www.videolan.org/
- Streamlink (for testing): https://streamlink.github.io/

### Testing
- HLS Validator: https://hlsvalidator.appspot.com/
- Stream Test Tool: https://www.wowza.com/html/mobile.html

---

**Setup complete! 🎉**

Pilih opsi yang sesuai dengan budget dan kebutuhan scale Anda:
- **Self-hosted**: Kontrol penuh, cost-effective untuk traffic medium
- **AWS/Cloud**: Scalable, reliable, tapi lebih mahal
- **Cloudflare Stream**: Sangat mudah, tapi terbatas customization

Untuk pemula, saya rekomendasikan mulai dengan **Cloudflare Stream** atau **self-hosted Docker setup** karena paling mudah di-setup dan di-maintain.
