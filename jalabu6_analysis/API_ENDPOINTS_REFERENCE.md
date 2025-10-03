# 🔌 API Endpoints Reference - JalaLive Clone

## 📋 Daftar Lengkap API Endpoints yang Harus Dibuat

Berdasarkan analisis website JalaLive, berikut adalah daftar lengkap endpoint API yang perlu diimplementasikan:

---

## 🔐 AUTHENTICATION & USER MANAGEMENT

### Auth Endpoints

#### 1. Register User
```http
POST /api/auth/register
```
**Body:**
```json
{
  "fname": "username",
  "email": "user@example.com",
  "phonenum": "+628123456789",
  "password": "securePassword123",
  "nickname": "DisplayName"
}
```
**Response:**
```json
{
  "ret": 0,
  "message": "Registration successful",
  "user": {
    "uid": 12345,
    "fid": "FID12345",
    "fname": "username",
    "nickname": "DisplayName",
    "email": "user@example.com"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "fastkey": "quickLoginKey123"
}
```

---

#### 2. Customer Login
```http
POST /api/auth/login
```
**Equivalent to:** `app/encryptionCustomerLoginFree`

**Body:**
```json
{
  "username": "username_or_email",
  "password": "password123"
}
```
**Response:**
```json
{
  "ret": 0,
  "user": {
    "uid": 12345,
    "fid": "FID12345",
    "nickname": "DisplayName",
    "fname": "username",
    "email": "user@example.com",
    "phonenum": "+628123456789",
    "headurl": "https://cdn.example.com/avatar.jpg",
    "usertype": "customer"
  },
  "token": "jwt_token_here",
  "fastkey": "fast_login_key",
  "server": ["wss://socket1.example.com", "wss://socket2.example.com"]
}
```

---

#### 3. Guest/Tourist Login
```http
POST /api/auth/guest-login
```
**Equivalent to:** `app/encryptionTouristsFree`

**Body:**
```json
{
  "deviceid": "device_unique_id"
}
```
**Response:**
```json
{
  "ret": 0,
  "user": {
    "uid": 99999,
    "nickname": "Guest_12345",
    "usertype": "guest"
  },
  "token": "guest_token",
  "server": ["wss://socket1.example.com"]
}
```

---

#### 4. Fast Login
```http
POST /api/auth/fast-login
```
**Equivalent to:** `IMUser.fastLogin`

**Body:**
```json
{
  "fastkey": "stored_fast_key",
  "deviceid": "device_id"
}
```

---

#### 5. Verify Login
```http
POST /api/auth/verify
```
**Equivalent to:** `IMUser.verifyLogin`

**Headers:**
```
Authorization: Bearer {token}
```
**Response:**
```json
{
  "ret": 0,
  "valid": true,
  "user": {
    "uid": 12345,
    "nickname": "DisplayName"
  }
}
```

---

#### 6. Get Validation Code
```http
POST /api/auth/send-code
```
**Equivalent to:** `IMTools.getValid`

**Body:**
```json
{
  "phonenum": "+628123456789",
  "type": "register" // or "reset_password"
}
```

---

#### 7. Get Validation Code by Email
```http
POST /api/auth/send-code-email
```
**Equivalent to:** `IMTools.getValidByEmail`

**Body:**
```json
{
  "email": "user@example.com",
  "type": "register"
}
```

---

#### 8. Forgot Password
```http
POST /api/auth/forgot-password
```
**Equivalent to:** `IMTools.forgetLoginPassByEmail`

**Body:**
```json
{
  "email": "user@example.com"
}
```

---

#### 9. Change Password
```http
POST /api/auth/change-password
```
**Equivalent to:** `IMTools.modifyLoginPassWD`

**Headers:**
```
Authorization: Bearer {token}
```
**Body:**
```json
{
  "old_password": "oldPassword123",
  "new_password": "newPassword456"
}
```

---

#### 10. Update User Info
```http
PUT /api/user/profile
```
**Equivalent to:** `IMUser.setAccountInfo`

**Headers:**
```
Authorization: Bearer {token}
```
**Body:**
```json
{
  "nickname": "NewNickname",
  "firstname": "John",
  "lastname": "Doe",
  "email": "newemail@example.com",
  "avatar": "base64_or_url"
}
```

---

## 📺 LIVE STREAMING ENDPOINTS

### Stream Management

#### 11. Get Server Config
```http
GET /api/config/server
```
**Equivalent to:** `app/encryptionServerConfig`

**Response:**
```json
{
  "ret": 0,
  "config": {
    "socketServers": ["wss://socket1.example.com", "wss://socket2.example.com"],
    "cdnUrl": "https://cdn.example.com",
    "streamServer": "rtmp://stream.example.com/live",
    "hlsPath": "https://hls.example.com",
    "chatEnabled": true,
    "maxMessageLength": 500
  }
}
```

---

#### 12. Get Live Stream Info
```http
GET /api/stream/live/:streamId
```
**Equivalent to:** `app/encryptionLiveInfo`

**Response:**
```json
{
  "ret": 0,
  "stream": {
    "stream_id": 123,
    "host_id": 456,
    "title": "Match Live: Team A vs Team B",
    "description": "Watch the exciting match live!",
    "stream_url": "https://hls.example.com/stream123/index.m3u8",
    "thumbnail": "https://cdn.example.com/thumb.jpg",
    "viewer_count": 1523,
    "status": "live",
    "quality_options": ["1080p", "720p", "480p", "360p"],
    "started_at": "2025-10-03T14:30:00Z",
    "host": {
      "host_id": 456,
      "nickname": "ProStreamer",
      "avatar": "https://cdn.example.com/avatar.jpg",
      "follower_count": 5432
    }
  }
}
```

---

#### 13. Get Detail Live Stream
```http
GET /api/stream/detail/:streamId
```
**Equivalent to:** `app/encryptionDetailLive`

**Response:** Similar to above but with more detailed info including chat settings, rules, etc.

---

#### 14. Get Live Record List
```http
GET /api/stream/records/:hostId
```
**Equivalent to:** `app/encryptionLiveRecordList`

**Query Params:**
```
?page=1&limit=20
```

**Response:**
```json
{
  "ret": 0,
  "records": [
    {
      "record_id": 789,
      "stream_id": 123,
      "title": "Previous Match Highlights",
      "video_url": "https://cdn.example.com/record789.mp4",
      "thumbnail": "https://cdn.example.com/thumb789.jpg",
      "duration": 7235,
      "view_count": 2341,
      "created_at": "2025-10-01T20:00:00Z"
    }
  ],
  "pagination": {
    "current_page": 1,
    "total_pages": 5,
    "total_records": 98
  }
}
```

---

### Host Management

#### 15. Get Host Info
```http
GET /api/host/:hostId
```
**Equivalent to:** `app/encryptionHostInfo`

**Response:**
```json
{
  "ret": 0,
  "host": {
    "host_id": 456,
    "user_id": 12345,
    "nickname": "ProStreamer",
    "avatar": "https://cdn.example.com/avatar.jpg",
    "bio": "Professional sports streamer",
    "follower_count": 5432,
    "stream_count": 234,
    "total_views": 125000,
    "is_verified": true,
    "is_hot_play": true,
    "status": "live", // or "offline"
    "current_stream": {
      "stream_id": 123,
      "title": "Live Now!",
      "viewer_count": 1523
    }
  }
}
```

---

#### 16. Get Recommended Hosts
```http
GET /api/host/recommend
```
**Equivalent to:** `app/encryptionTypeHostRecomm`

**Query Params:**
```
?type=all&page=1&limit=20
```

**Response:**
```json
{
  "ret": 0,
  "hosts": [
    {
      "host_id": 456,
      "nickname": "ProStreamer",
      "avatar": "https://cdn.example.com/avatar.jpg",
      "follower_count": 5432,
      "is_live": true,
      "current_viewers": 1523,
      "recommendation_score": 0.95
    }
  ]
}
```

---

#### 17. Get Hot/Popular Hosts
```http
GET /api/host/hot-play
```
**Equivalent to:** `app/encryptionTypeHostRecommHotPlay`

**Response:** Similar structure to recommended hosts

---

#### 18. Get New Hosts
```http
GET /api/host/new
```
**Equivalent to:** `app/encryptionTypeHostRecommNew`

---

#### 19. Follow Host
```http
POST /api/host/follow
```
**Equivalent to:** `app/encryptionFollowHost`

**Headers:**
```
Authorization: Bearer {token}
```
**Body:**
```json
{
  "host_id": 456
}
```

---

#### 20. Check Follow Status
```http
GET /api/host/follow-status/:hostId
```
**Equivalent to:** `app/encryptionCheckFollowHost`

**Headers:**
```
Authorization: Bearer {token}
```

**Response:**
```json
{
  "ret": 0,
  "is_following": true
}
```

---

## ⚽ MATCH ENDPOINTS

#### 21. Get Match Info
```http
GET /api/match/:matchId
```
**Equivalent to:** `app/encryptionMatchInfo`

**Response:**
```json
{
  "ret": 0,
  "match": {
    "match_id": 789,
    "home_team": "Team A",
    "away_team": "Team B",
    "home_logo": "https://cdn.example.com/teamA.png",
    "away_logo": "https://cdn.example.com/teamB.png",
    "sport_type": "football",
    "league_name": "Premier League",
    "match_date": "2025-10-03",
    "match_time": "20:00:00",
    "status": "live",
    "home_score": 2,
    "away_score": 1,
    "viewer_count": 5234,
    "follower_count": 1234,
    "stream_available": true,
    "streams": [
      {
        "stream_id": 123,
        "host_id": 456,
        "host_nickname": "ProStreamer",
        "viewer_count": 1523
      }
    ]
  }
}
```

---

#### 22. Get Match Data/List
```http
GET /api/match/list
```
**Equivalent to:** `app/encryptionMatchData`

**Query Params:**
```
?date=2025-10-03&sport_type=football&status=live&page=1&limit=20
```

**Response:**
```json
{
  "ret": 0,
  "matches": [
    {
      "match_id": 789,
      "home_team": "Team A",
      "away_team": "Team B",
      "match_date": "2025-10-03",
      "match_time": "20:00:00",
      "status": "live",
      "home_score": 2,
      "away_score": 1
    }
  ],
  "pagination": {
    "current_page": 1,
    "total_pages": 10,
    "total_matches": 195
  }
}
```

---

#### 23. Get Latest 6 Matches
```http
GET /api/match/latest
```
**Equivalent to:** `app/encryptionMatchNew6`

**Response:**
```json
{
  "ret": 0,
  "matches": [
    // Array of 6 most recent/upcoming matches
  ]
}
```

---

#### 24. Get Recommended Matches
```http
GET /api/match/recommend
```
**Equivalent to:** `app/encryptionRecommMatch`

**Headers:**
```
Authorization: Bearer {token}
```

---

#### 25. Get Match Lineup
```http
GET /api/match/:matchId/lineup
```
**Equivalent to:** `app/encryptionMatchLineUp`

**Response:**
```json
{
  "ret": 0,
  "lineup": {
    "home_team": {
      "formation": "4-3-3",
      "players": [
        {
          "player_id": 1,
          "name": "John Doe",
          "number": 10,
          "position": "Forward"
        }
      ]
    },
    "away_team": {
      "formation": "4-4-2",
      "players": []
    }
  }
}
```

---

#### 26. Get Match Exponent/Odds Changes
```http
GET /api/match/:matchId/exponent
```
**Equivalent to:** `app/encryptionMatchExponentChange`

**Response:**
```json
{
  "ret": 0,
  "exponent": {
    "home_win": 1.75,
    "draw": 3.20,
    "away_win": 4.50,
    "over_under": {
      "2.5": {
        "over": 1.85,
        "under": 1.95
      }
    },
    "last_updated": "2025-10-03T19:45:00Z"
  },
  "history": [
    {
      "timestamp": "2025-10-03T19:00:00Z",
      "home_win": 1.80,
      "draw": 3.10,
      "away_win": 4.30
    }
  ]
}
```

---

#### 27. Check Hosts for Match
```http
GET /api/match/:matchId/hosts
```
**Equivalent to:** `app/encryptionMatchCheckHost`

**Response:**
```json
{
  "ret": 0,
  "hosts": [
    {
      "host_id": 456,
      "stream_id": 123,
      "nickname": "ProStreamer",
      "avatar": "https://cdn.example.com/avatar.jpg",
      "viewer_count": 1523,
      "quality": "1080p"
    }
  ]
}
```

---

#### 28. Check Other Hosts for Match
```http
GET /api/match/:matchId/hosts/other
```
**Equivalent to:** `app/encryptionMatchCheckHostOther`

---

#### 29. Follow Match
```http
POST /api/match/follow
```
**Equivalent to:** `app/encryptionFollowMatch`

**Headers:**
```
Authorization: Bearer {token}
```
**Body:**
```json
{
  "match_id": 789
}
```

---

## 💬 CHAT ENDPOINTS

#### 30. Send Chat Message
```http
POST /api/chat/message
```
**Equivalent to:** `IMTools.sendChatMsg`

**Headers:**
```
Authorization: Bearer {token}
```
**Body:**
```json
{
  "stream_id": 123,
  "message_type": "text",
  "content": "Great match!"
}
```

**Response:**
```json
{
  "ret": 0,
  "message": {
    "message_id": 99999,
    "stream_id": 123,
    "user": {
      "uid": 12345,
      "nickname": "DisplayName",
      "avatar": "https://cdn.example.com/avatar.jpg"
    },
    "content": "Great match!",
    "created_at": "2025-10-03T20:15:30Z"
  }
}
```

---

#### 31. Upload Chat Image
```http
POST /api/chat/upload-image
```

**Headers:**
```
Authorization: Bearer {token}
Content-Type: multipart/form-data
```
**Body:**
```
file: (binary)
stream_id: 123
```

**Response:**
```json
{
  "ret": 0,
  "image_url": "https://cdn.example.com/chat/image123.jpg",
  "message_id": 99999
}
```

---

#### 32. Shield/Block Message
```http
POST /api/chat/shield
```
**Equivalent to:** `app/encryptionMsgShield`

**Headers:**
```
Authorization: Bearer {admin_token}
```
**Body:**
```json
{
  "message_id": 99999,
  "reason": "spam"
}
```

---

## 📰 NEWS ENDPOINTS

#### 33. Get News List
```http
GET /api/news/list
```
**Equivalent to:** `app/encryptionNewsData`

**Query Params:**
```
?category=football&page=1&limit=20
```

**Response:**
```json
{
  "ret": 0,
  "news": [
    {
      "news_id": 555,
      "title": "Team A Wins Championship",
      "slug": "team-a-wins-championship",
      "excerpt": "In an exciting final match...",
      "cover_image": "https://cdn.example.com/news555.jpg",
      "category": "football",
      "author": {
        "uid": 12345,
        "nickname": "SportEditor"
      },
      "view_count": 5234,
      "published_at": "2025-10-03T10:00:00Z"
    }
  ],
  "pagination": {
    "current_page": 1,
    "total_pages": 25,
    "total_news": 492
  }
}
```

---

#### 34. Get News Detail
```http
GET /api/news/:newsId
```
**Equivalent to:** `app/encryptionNewsDetail`

**Response:**
```json
{
  "ret": 0,
  "news": {
    "news_id": 555,
    "title": "Team A Wins Championship",
    "slug": "team-a-wins-championship",
    "content": "<p>Full article content here...</p>",
    "cover_image": "https://cdn.example.com/news555.jpg",
    "category": "football",
    "author": {
      "uid": 12345,
      "nickname": "SportEditor",
      "avatar": "https://cdn.example.com/author.jpg"
    },
    "view_count": 5234,
    "published_at": "2025-10-03T10:00:00Z",
    "related_news": [
      {
        "news_id": 554,
        "title": "Related Article",
        "cover_image": "https://cdn.example.com/news554.jpg"
      }
    ]
  }
}
```

---

## 🔍 SEARCH ENDPOINT

#### 35. Search
```http
GET /api/search
```
**Equivalent to:** `app/encryptionHomeSearchData`

**Query Params:**
```
?q=team+a&type=all&page=1&limit=20
```
**Types:** `all`, `matches`, `hosts`, `news`, `streams`

**Response:**
```json
{
  "ret": 0,
  "results": {
    "matches": [
      {
        "match_id": 789,
        "home_team": "Team A",
        "away_team": "Team B",
        "match_date": "2025-10-03"
      }
    ],
    "hosts": [
      {
        "host_id": 456,
        "nickname": "TeamA Fan",
        "avatar": "https://cdn.example.com/avatar.jpg"
      }
    ],
    "news": [
      {
        "news_id": 555,
        "title": "Team A Wins Championship"
      }
    ]
  },
  "total_results": 47
}
```

---

## 📊 ANALYTICS & SYSTEM

#### 36. Get Version
```http
GET /api/version
```
**Equivalent to:** `app/encryptionVersion`

**Response:**
```json
{
  "ret": 0,
  "version": "1.0.5",
  "build": "20251003",
  "force_update": false,
  "update_url": "https://example.com/download"
}
```

---

#### 37. Pixel/Analytics Track
```http
POST /api/analytics/pixel
```
**Equivalent to:** `app/encryptionPixel`

**Body:**
```json
{
  "event": "page_view",
  "page": "/live/123",
  "metadata": {
    "referrer": "https://google.com",
    "user_agent": "Mozilla/5.0..."
  }
}
```

---

#### 38. Save Client Error Log
```http
POST /api/log/error
```
**Equivalent to:** `IMTools.saveClienterrorlog`

**Body:**
```json
{
  "error_type": "javascript_error",
  "message": "Cannot read property 'xyz' of undefined",
  "stack_trace": "Error at...",
  "user_agent": "Mozilla/5.0...",
  "url": "https://example.com/live/123",
  "timestamp": "2025-10-03T20:30:00Z"
}
```

---

#### 39. Test Network
```http
GET /api/test/network
```
**Equivalent to:** `IMTools.testNet`

**Response:**
```json
{
  "ret": 0,
  "status": "ok",
  "latency": 45,
  "server": "server-1"
}
```

---

## 📤 FILE UPLOAD ENDPOINTS

#### 40. Get Upload URL
```http
POST /api/upload/get-url
```

**Headers:**
```
Authorization: Bearer {token}
```
**Body:**
```json
{
  "file_type": "image/jpeg",
  "file_size": 2048576,
  "upload_type": "avatar"
}
```

**Response:**
```json
{
  "ret": 0,
  "upload_url": "https://cdn.example.com/upload/signed-url",
  "public_url": "https://cdn.example.com/avatars/user12345.jpg",
  "expires_at": "2025-10-03T21:00:00Z"
}
```

---

#### 41. Upload File
```http
POST /api/upload/file
```

**Headers:**
```
Authorization: Bearer {token}
Content-Type: multipart/form-data
```
**Body:**
```
file: (binary)
type: "avatar" | "chat_image" | "news_cover"
```

**Response:**
```json
{
  "ret": 0,
  "file_url": "https://cdn.example.com/uploads/file123.jpg",
  "file_size": 2048576,
  "mime_type": "image/jpeg"
}
```

---

## 🎯 RESPONSE FORMAT STANDARD

### Success Response
```json
{
  "ret": 0,
  "message": "Success",
  "data": {
    // Actual data here
  }
}
```

### Error Response
```json
{
  "ret": 1, // or error code
  "message": "Error description",
  "errors": {
    "field_name": ["Error message 1", "Error message 2"]
  }
}
```

### Error Codes
```
0: Success
1: General error
401: Unauthorized
403: Forbidden
404: Not found
422: Validation error
429: Too many requests
500: Internal server error
```

---

## 🔒 AUTHENTICATION HEADER

All authenticated endpoints require:
```
Authorization: Bearer {jwt_token}
```

---

## 🌐 BASE URL

Development:
```
http://localhost:8000/api/v1
```

Production:
```
https://api.yourdomain.com/api/v1
```

---

## 📝 NOTES

1. **Encryption**: Original website uses prefix "encryption" in endpoint names, kemungkinan ada layer encryption tambahan
2. **Rate Limiting**: Implement rate limiting untuk semua endpoints
3. **Pagination**: Standard format `?page=1&limit=20`
4. **Date Format**: ISO 8601 format (`2025-10-03T20:00:00Z`)
5. **Image URLs**: Always return full CDN URLs
6. **Soft Delete**: Consider using soft deletes untuk data penting
7. **Caching**: Cache responses yang tidak sering berubah (matches, news)
8. **WebSocket**: Real-time updates menggunakan Socket.io untuk chat & viewer count

---

**Total Endpoints: 41+**
**Estimated Development Time: 3-4 bulan**
