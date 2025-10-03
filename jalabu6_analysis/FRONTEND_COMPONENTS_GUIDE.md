# 🎨 Frontend Components Guide - Vue.js Implementation

## 📦 Component Structure & Implementation

Panduan lengkap untuk membuat komponen-komponen frontend yang diperlukan untuk website serupa JalaLive.

---

## 🏠 LAYOUT COMPONENTS

### 1. MainLayout.vue
```vue
<template>
  <div class="main-layout">
    <AppHeader />
    <div class="content-wrapper">
      <AppSidebar v-if="showSidebar" />
      <main class="main-content">
        <router-view v-slot="{ Component }">
          <transition name="fade" mode="out-in">
            <component :is="Component" />
          </transition>
        </router-view>
      </main>
    </div>
    <AppFooter />
    <GlobalChat v-if="user" />
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';
import { useRoute } from 'vue-router';
import { useUserStore } from '@/stores/user';

const route = useRoute();
const userStore = useUserStore();

const showSidebar = computed(() => {
  return !['login', 'register'].includes(route.name);
});

const user = computed(() => userStore.user);
</script>

<style scoped lang="scss">
.main-layout {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.content-wrapper {
  flex: 1;
  display: flex;
}

.main-content {
  flex: 1;
  padding: 20px;
  background: #f5f5f5;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
```

---

### 2. AppHeader.vue
```vue
<template>
  <header class="app-header">
    <div class="container">
      <div class="header-left">
        <router-link to="/" class="logo">
          <img src="@/assets/logo.png" alt="Logo" />
          <span>SportsLive</span>
        </router-link>
        
        <nav class="main-nav">
          <router-link to="/">Home</router-link>
          <router-link to="/live">Live Streams</router-link>
          <router-link to="/matches">Matches</router-link>
          <router-link to="/news">News</router-link>
        </nav>
      </div>

      <div class="header-right">
        <SearchBox />
        
        <template v-if="user">
          <NotificationBell />
          <UserDropdown :user="user" />
        </template>
        <template v-else>
          <el-button @click="login">Login</el-button>
          <el-button type="primary" @click="register">Register</el-button>
        </template>
      </div>
    </div>
  </header>
</template>

<script setup>
import { computed } from 'vue';
import { useRouter } from 'vue-router';
import { useUserStore } from '@/stores/user';
import SearchBox from './SearchBox.vue';
import NotificationBell from './NotificationBell.vue';
import UserDropdown from './UserDropdown.vue';

const router = useRouter();
const userStore = useUserStore();

const user = computed(() => userStore.user);

const login = () => router.push('/login');
const register = () => router.push('/register');
</script>

<style scoped lang="scss">
.app-header {
  background: #1a1a1a;
  color: white;
  padding: 0 20px;
  height: 60px;
  display: flex;
  align-items: center;
  position: sticky;
  top: 0;
  z-index: 1000;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);

  .container {
    width: 100%;
    max-width: 1400px;
    margin: 0 auto;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .header-left {
    display: flex;
    align-items: center;
    gap: 40px;
  }

  .logo {
    display: flex;
    align-items: center;
    gap: 10px;
    text-decoration: none;
    color: white;
    font-size: 20px;
    font-weight: bold;

    img {
      height: 40px;
    }
  }

  .main-nav {
    display: flex;
    gap: 24px;

    a {
      color: rgba(255, 255, 255, 0.8);
      text-decoration: none;
      transition: color 0.3s;

      &:hover,
      &.router-link-active {
        color: white;
      }
    }
  }

  .header-right {
    display: flex;
    align-items: center;
    gap: 16px;
  }
}

@media (max-width: 768px) {
  .main-nav {
    display: none;
  }
}
</style>
```

---

### 3. AppSidebar.vue
```vue
<template>
  <aside class="app-sidebar">
    <div class="sidebar-section">
      <h3>Popular Hosts</h3>
      <HostListItem
        v-for="host in popularHosts"
        :key="host.host_id"
        :host="host"
        compact
      />
    </div>

    <div class="sidebar-section">
      <h3>Live Matches</h3>
      <MatchListItem
        v-for="match in liveMatches"
        :key="match.match_id"
        :match="match"
        compact
      />
    </div>

    <div class="sidebar-section">
      <h3>Following</h3>
      <HostListItem
        v-for="host in followingHosts"
        :key="host.host_id"
        :host="host"
        compact
      />
    </div>
  </aside>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import { useStreamStore } from '@/stores/stream';
import HostListItem from '@/components/host/HostListItem.vue';
import MatchListItem from '@/components/match/MatchListItem.vue';

const streamStore = useStreamStore();

const popularHosts = ref([]);
const liveMatches = ref([]);
const followingHosts = ref([]);

onMounted(async () => {
  popularHosts.value = await streamStore.getPopularHosts();
  liveMatches.value = await streamStore.getLiveMatches();
  followingHosts.value = await streamStore.getFollowingHosts();
});
</script>

<style scoped lang="scss">
.app-sidebar {
  width: 280px;
  background: white;
  border-right: 1px solid #e0e0e0;
  padding: 20px;
  overflow-y: auto;
  height: calc(100vh - 60px);

  .sidebar-section {
    margin-bottom: 30px;

    h3 {
      font-size: 16px;
      font-weight: 600;
      margin-bottom: 12px;
      color: #333;
    }
  }
}

@media (max-width: 1024px) {
  .app-sidebar {
    display: none;
  }
}
</style>
```

---

## 📺 VIDEO PLAYER COMPONENTS

### 4. VideoPlayer.vue
```vue
<template>
  <div class="video-player-wrapper">
    <video
      ref="videoRef"
      class="video-js vjs-default-skin"
      controls
      preload="auto"
      :poster="poster"
    >
      <source :src="streamUrl" type="application/x-mpegURL" />
    </video>

    <div v-if="showControls" class="custom-controls">
      <QualitySelector
        v-model="selectedQuality"
        :qualities="availableQualities"
        @change="changeQuality"
      />
      <ViewerCount :count="viewerCount" />
    </div>

    <div v-if="loading" class="loading-overlay">
      <el-icon class="is-loading"><Loading /></el-icon>
      <p>Loading stream...</p>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, watch } from 'vue';
import videojs from 'video.js';
import 'video.js/dist/video-js.css';
import { Loading } from '@element-plus/icons-vue';
import QualitySelector from './QualitySelector.vue';
import ViewerCount from './ViewerCount.vue';

const props = defineProps({
  streamUrl: {
    type: String,
    required: true
  },
  poster: {
    type: String,
    default: ''
  },
  autoplay: {
    type: Boolean,
    default: false
  },
  showControls: {
    type: Boolean,
    default: true
  }
});

const emit = defineEmits(['ready', 'play', 'pause', 'ended', 'error']);

const videoRef = ref(null);
const player = ref(null);
const loading = ref(true);
const selectedQuality = ref('auto');
const availableQualities = ref(['auto', '1080p', '720p', '480p', '360p']);
const viewerCount = ref(0);

onMounted(() => {
  initPlayer();
});

onBeforeUnmount(() => {
  if (player.value) {
    player.value.dispose();
  }
});

watch(() => props.streamUrl, (newUrl) => {
  if (player.value && newUrl) {
    player.value.src({
      src: newUrl,
      type: 'application/x-mpegURL'
    });
  }
});

const initPlayer = () => {
  player.value = videojs(videoRef.value, {
    fluid: true,
    responsive: true,
    autoplay: props.autoplay,
    html5: {
      hls: {
        enableLowInitialPlaylist: true,
        smoothQualityChange: true,
        overrideNative: true
      }
    }
  });

  player.value.ready(() => {
    loading.value = false;
    emit('ready', player.value);
  });

  player.value.on('play', () => emit('play'));
  player.value.on('pause', () => emit('pause'));
  player.value.on('ended', () => emit('ended'));
  player.value.on('error', (error) => {
    loading.value = false;
    emit('error', error);
  });
};

const changeQuality = (quality) => {
  // Implement quality change logic
  console.log('Changing quality to:', quality);
};
</script>

<style scoped lang="scss">
.video-player-wrapper {
  position: relative;
  width: 100%;
  background: #000;
  border-radius: 8px;
  overflow: hidden;

  .video-js {
    width: 100%;
    height: 100%;
  }

  .custom-controls {
    position: absolute;
    top: 10px;
    right: 10px;
    display: flex;
    gap: 10px;
    z-index: 10;
  }

  .loading-overlay {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    background: rgba(0, 0, 0, 0.8);
    color: white;
    z-index: 100;

    .el-icon {
      font-size: 48px;
      margin-bottom: 16px;
    }
  }
}
</style>
```

---

### 5. QualitySelector.vue
```vue
<template>
  <el-dropdown @command="handleCommand">
    <el-button type="info" size="small" round>
      <el-icon><VideoCamera /></el-icon>
      {{ modelValue }}
    </el-button>
    <template #dropdown>
      <el-dropdown-menu>
        <el-dropdown-item
          v-for="quality in qualities"
          :key="quality"
          :command="quality"
          :class="{ active: quality === modelValue }"
        >
          <el-icon v-if="quality === modelValue"><Check /></el-icon>
          {{ quality }}
        </el-dropdown-item>
      </el-dropdown-menu>
    </template>
  </el-dropdown>
</template>

<script setup>
import { VideoCamera, Check } from '@element-plus/icons-vue';

defineProps({
  modelValue: {
    type: String,
    default: 'auto'
  },
  qualities: {
    type: Array,
    default: () => ['auto', '1080p', '720p', '480p', '360p']
  }
});

const emit = defineEmits(['update:modelValue', 'change']);

const handleCommand = (quality) => {
  emit('update:modelValue', quality);
  emit('change', quality);
};
</script>

<style scoped lang="scss">
.active {
  color: var(--el-color-primary);
  font-weight: bold;
}
</style>
```

---

## 💬 CHAT COMPONENTS

### 6. ChatBox.vue
```vue
<template>
  <div class="chat-box">
    <div class="chat-header">
      <h3>Live Chat</h3>
      <span class="online-count">{{ onlineCount }} online</span>
    </div>

    <div ref="messagesContainer" class="chat-messages">
      <ChatMessage
        v-for="message in messages"
        :key="message.message_id"
        :message="message"
        @shield="handleShield"
      />
      
      <div v-if="loading" class="loading">
        <el-icon class="is-loading"><Loading /></el-icon>
      </div>
    </div>

    <div class="chat-input-wrapper">
      <ChatInput
        v-if="user"
        v-model="messageText"
        @send="sendMessage"
        @image="handleImageUpload"
      />
      <div v-else class="login-prompt">
        <el-button type="primary" @click="login">
          Login to chat
        </el-button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, nextTick, onMounted, onBeforeUnmount } from 'vue';
import { useRouter } from 'vue-router';
import { useUserStore } from '@/stores/user';
import { useChatStore } from '@/stores/chat';
import { useSocketStore } from '@/stores/socket';
import { Loading } from '@element-plus/icons-vue';
import ChatMessage from './ChatMessage.vue';
import ChatInput from './ChatInput.vue';

const props = defineProps({
  streamId: {
    type: Number,
    required: true
  }
});

const router = useRouter();
const userStore = useUserStore();
const chatStore = useChatStore();
const socketStore = useSocketStore();

const messagesContainer = ref(null);
const messageText = ref('');
const loading = ref(false);

const user = computed(() => userStore.user);
const messages = computed(() => chatStore.getMessages(props.streamId));
const onlineCount = computed(() => chatStore.getOnlineCount(props.streamId));

onMounted(async () => {
  // Join chat room
  await chatStore.joinRoom(props.streamId);
  
  // Listen for new messages
  socketStore.on('chat:message', handleNewMessage);
  socketStore.on('chat:online', handleOnlineCount);
  
  scrollToBottom();
});

onBeforeUnmount(() => {
  chatStore.leaveRoom(props.streamId);
  socketStore.off('chat:message', handleNewMessage);
  socketStore.off('chat:online', handleOnlineCount);
});

watch(messages, () => {
  nextTick(() => scrollToBottom());
});

const sendMessage = async () => {
  if (!messageText.value.trim()) return;
  
  await chatStore.sendMessage(props.streamId, messageText.value);
  messageText.value = '';
};

const handleImageUpload = async (file) => {
  await chatStore.sendImage(props.streamId, file);
};

const handleShield = async (messageId) => {
  await chatStore.shieldMessage(messageId);
};

const handleNewMessage = (message) => {
  if (message.stream_id === props.streamId) {
    chatStore.addMessage(message);
  }
};

const handleOnlineCount = (data) => {
  if (data.stream_id === props.streamId) {
    chatStore.setOnlineCount(props.streamId, data.count);
  }
};

const scrollToBottom = () => {
  if (messagesContainer.value) {
    messagesContainer.value.scrollTop = messagesContainer.value.scrollHeight;
  }
};

const login = () => {
  router.push('/login');
};
</script>

<style scoped lang="scss">
.chat-box {
  display: flex;
  flex-direction: column;
  height: 100%;
  background: white;
  border-radius: 8px;
  overflow: hidden;

  .chat-header {
    padding: 16px;
    border-bottom: 1px solid #e0e0e0;
    display: flex;
    justify-content: space-between;
    align-items: center;

    h3 {
      margin: 0;
      font-size: 16px;
      font-weight: 600;
    }

    .online-count {
      font-size: 12px;
      color: #666;
      display: flex;
      align-items: center;
      gap: 4px;

      &::before {
        content: '';
        display: inline-block;
        width: 8px;
        height: 8px;
        border-radius: 50%;
        background: #52c41a;
      }
    }
  }

  .chat-messages {
    flex: 1;
    padding: 16px;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    gap: 12px;

    .loading {
      display: flex;
      justify-content: center;
      padding: 20px;
    }
  }

  .chat-input-wrapper {
    border-top: 1px solid #e0e0e0;

    .login-prompt {
      padding: 16px;
      text-align: center;
    }
  }
}
</style>
```

---

### 7. ChatMessage.vue
```vue
<template>
  <div class="chat-message" :class="{ 'is-shielded': message.is_shielded }">
    <div class="user-avatar">
      <el-avatar :src="message.user.avatar" :size="32">
        {{ message.user.nickname.charAt(0) }}
      </el-avatar>
    </div>

    <div class="message-content">
      <div class="message-header">
        <span class="username">{{ message.user.nickname }}</span>
        <span class="timestamp">{{ formatTime(message.created_at) }}</span>
      </div>

      <div v-if="!message.is_shielded" class="message-body">
        <p v-if="message.message_type === 'text'">{{ message.content }}</p>
        <img
          v-else-if="message.message_type === 'image'"
          :src="message.image_url"
          alt="Chat image"
          class="chat-image"
          @click="previewImage"
        />
      </div>
      <div v-else class="shielded-message">
        Message has been removed
      </div>
    </div>

    <el-dropdown v-if="canModerate" @command="handleCommand">
      <el-icon class="more-icon"><MoreFilled /></el-icon>
      <template #dropdown>
        <el-dropdown-menu>
          <el-dropdown-item command="shield">Shield</el-dropdown-item>
          <el-dropdown-item command="ban">Ban User</el-dropdown-item>
        </el-dropdown-menu>
      </template>
    </el-dropdown>
  </div>
</template>

<script setup>
import { computed } from 'vue';
import { useUserStore } from '@/stores/user';
import { MoreFilled } from '@element-plus/icons-vue';
import dayjs from 'dayjs';
import relativeTime from 'dayjs/plugin/relativeTime';

dayjs.extend(relativeTime);

const props = defineProps({
  message: {
    type: Object,
    required: true
  }
});

const emit = defineEmits(['shield', 'ban']);

const userStore = useUserStore();

const canModerate = computed(() => {
  return userStore.user?.usertype === 'admin' || userStore.user?.usertype === 'moderator';
});

const formatTime = (timestamp) => {
  return dayjs(timestamp).fromNow();
};

const previewImage = () => {
  // Implement image preview
};

const handleCommand = (command) => {
  if (command === 'shield') {
    emit('shield', props.message.message_id);
  } else if (command === 'ban') {
    emit('ban', props.message.user.uid);
  }
};
</script>

<style scoped lang="scss">
.chat-message {
  display: flex;
  gap: 12px;
  align-items: flex-start;

  &.is-shielded {
    opacity: 0.5;
  }

  .user-avatar {
    flex-shrink: 0;
  }

  .message-content {
    flex: 1;
    min-width: 0;

    .message-header {
      display: flex;
      align-items: center;
      gap: 8px;
      margin-bottom: 4px;

      .username {
        font-weight: 600;
        font-size: 14px;
        color: #333;
      }

      .timestamp {
        font-size: 12px;
        color: #999;
      }
    }

    .message-body {
      p {
        margin: 0;
        font-size: 14px;
        line-height: 1.5;
        color: #666;
        word-wrap: break-word;
      }

      .chat-image {
        max-width: 200px;
        max-height: 200px;
        border-radius: 8px;
        cursor: pointer;
        transition: transform 0.2s;

        &:hover {
          transform: scale(1.05);
        }
      }
    }

    .shielded-message {
      font-size: 13px;
      color: #999;
      font-style: italic;
    }
  }

  .more-icon {
    cursor: pointer;
    color: #999;
    font-size: 18px;

    &:hover {
      color: #333;
    }
  }
}
</style>
```

---

### 8. ChatInput.vue
```vue
<template>
  <div class="chat-input">
    <el-input
      v-model="localValue"
      type="textarea"
      :rows="2"
      :maxlength="500"
      show-word-limit
      placeholder="Type a message..."
      @keydown.enter.exact.prevent="handleSend"
      @keydown.enter.shift.exact="handleNewLine"
    />

    <div class="input-actions">
      <el-upload
        :show-file-list="false"
        :before-upload="handleImageSelect"
        accept="image/*"
      >
        <el-button :icon="Picture" circle />
      </el-upload>

      <el-button type="primary" :icon="Promotion" @click="handleSend">
        Send
      </el-button>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue';
import { Picture, Promotion } from '@element-plus/icons-vue';
import { ElMessage } from 'element-plus';

const props = defineProps({
  modelValue: {
    type: String,
    default: ''
  }
});

const emit = defineEmits(['update:modelValue', 'send', 'image']);

const localValue = ref(props.modelValue);

watch(() => props.modelValue, (newVal) => {
  localValue.value = newVal;
});

watch(localValue, (newVal) => {
  emit('update:modelValue', newVal);
});

const handleSend = () => {
  if (!localValue.value.trim()) {
    ElMessage.warning('Please enter a message');
    return;
  }
  emit('send');
};

const handleNewLine = () => {
  localValue.value += '\n';
};

const handleImageSelect = (file) => {
  const isImage = file.type.startsWith('image/');
  if (!isImage) {
    ElMessage.error('You can only upload image files!');
    return false;
  }

  const isLt5M = file.size / 1024 / 1024 < 5;
  if (!isLt5M) {
    ElMessage.error('Image size must be less than 5MB!');
    return false;
  }

  emit('image', file);
  return false; // Prevent auto upload
};
</script>

<style scoped lang="scss">
.chat-input {
  padding: 16px;

  .input-actions {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: 8px;
  }
}
</style>
```

---

## ⚽ MATCH COMPONENTS

### 9. MatchCard.vue
```vue
<template>
  <div class="match-card" @click="goToMatch">
    <div class="match-header">
      <el-tag :type="statusType" size="small">{{ statusText }}</el-tag>
      <span class="league">{{ match.league_name }}</span>
    </div>

    <div class="match-body">
      <div class="team home-team">
        <img :src="match.home_logo" :alt="match.home_team" class="team-logo" />
        <span class="team-name">{{ match.home_team }}</span>
        <span v-if="isLive || isFinished" class="score">{{ match.home_score }}</span>
      </div>

      <div class="match-info">
        <div v-if="isScheduled" class="match-time">
          {{ formatMatchTime(match.match_date, match.match_time) }}
        </div>
        <div v-else class="vs">VS</div>
        <div v-if="match.stream_available" class="stream-indicator">
          <el-icon><VideoCamera /></el-icon>
          Live Stream Available
        </div>
      </div>

      <div class="team away-team">
        <span v-if="isLive || isFinished" class="score">{{ match.away_score }}</span>
        <span class="team-name">{{ match.away_team }}</span>
        <img :src="match.away_logo" :alt="match.away_team" class="team-logo" />
      </div>
    </div>

    <div class="match-footer">
      <div class="viewers">
        <el-icon><User /></el-icon>
        {{ match.viewer_count || 0 }} watching
      </div>
      <el-button
        :type="isFollowing ? 'success' : 'default'"
        size="small"
        @click.stop="toggleFollow"
      >
        <el-icon><Star /></el-icon>
        {{ isFollowing ? 'Following' : 'Follow' }}
      </el-button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';
import { useRouter } from 'vue-router';
import { VideoCamera, User, Star } from '@element-plus/icons-vue';
import { useMatchStore } from '@/stores/match';
import dayjs from 'dayjs';

const props = defineProps({
  match: {
    type: Object,
    required: true
  }
});

const router = useRouter();
const matchStore = useMatchStore();

const isFollowing = ref(false);

const isLive = computed(() => props.match.status === 'live');
const isFinished = computed(() => props.match.status === 'finished');
const isScheduled = computed(() => props.match.status === 'scheduled');

const statusType = computed(() => {
  switch (props.match.status) {
    case 'live': return 'danger';
    case 'finished': return 'info';
    default: return 'success';
  }
});

const statusText = computed(() => {
  switch (props.match.status) {
    case 'live': return 'LIVE';
    case 'finished': return 'FT';
    default: return 'UPCOMING';
  }
});

const formatMatchTime = (date, time) => {
  return dayjs(`${date} ${time}`).format('MMM DD, HH:mm');
};

const goToMatch = () => {
  router.push(`/match/${props.match.match_id}`);
};

const toggleFollow = async () => {
  isFollowing.value = !isFollowing.value;
  await matchStore.toggleFollow(props.match.match_id);
};
</script>

<style scoped lang="scss">
.match-card {
  background: white;
  border-radius: 12px;
  padding: 20px;
  cursor: pointer;
  transition: all 0.3s;
  border: 1px solid #e0e0e0;

  &:hover {
    transform: translateY(-4px);
    box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1);
  }

  .match-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 16px;

    .league {
      font-size: 13px;
      color: #999;
    }
  }

  .match-body {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 16px;
    gap: 16px;

    .team {
      flex: 1;
      display: flex;
      align-items: center;
      gap: 12px;

      &.home-team {
        flex-direction: row;
      }

      &.away-team {
        flex-direction: row-reverse;
      }

      .team-logo {
        width: 48px;
        height: 48px;
        object-fit: contain;
      }

      .team-name {
        font-size: 15px;
        font-weight: 600;
        flex: 1;
        text-align: center;
      }

      .score {
        font-size: 24px;
        font-weight: bold;
        color: #333;
      }
    }

    .match-info {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
      min-width: 100px;

      .match-time {
        font-size: 14px;
        color: #666;
        text-align: center;
      }

      .vs {
        font-size: 18px;
        font-weight: bold;
        color: #999;
      }

      .stream-indicator {
        display: flex;
        align-items: center;
        gap: 4px;
        font-size: 12px;
        color: #52c41a;
      }
    }
  }

  .match-footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding-top: 16px;
    border-top: 1px solid #f0f0f0;

    .viewers {
      display: flex;
      align-items: center;
      gap: 4px;
      font-size: 13px;
      color: #666;
    }
  }
}
</style>
```

---

Saya akan melanjutkan dengan komponen-komponen lainnya...

### 10. HostCard.vue
```vue
<template>
  <div class="host-card" @click="goToHost">
    <div class="host-avatar-wrapper">
      <el-avatar :src="host.avatar" :size="80">
        {{ host.nickname.charAt(0) }}
      </el-avatar>
      <el-badge
        v-if="host.is_live"
        value="LIVE"
        type="danger"
        class="live-badge"
      />
    </div>

    <div class="host-info">
      <h3 class="host-name">
        {{ host.nickname }}
        <el-icon v-if="host.is_verified" color="#1890ff">
          <CircleCheckFilled />
        </el-icon>
      </h3>
      
      <p class="host-bio">{{ host.bio || 'No bio yet' }}</p>

      <div class="host-stats">
        <div class="stat">
          <el-icon><User /></el-icon>
          {{ formatNumber(host.follower_count) }} followers
        </div>
        <div v-if="host.is_live" class="stat">
          <el-icon><View /></el-icon>
          {{ formatNumber(host.current_viewers) }} watching
        </div>
      </div>

      <el-button
        :type="isFollowing ? 'success' : 'primary'"
        size="small"
        block
        @click.stop="toggleFollow"
      >
        {{ isFollowing ? 'Following' : 'Follow' }}
      </el-button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';
import { CircleCheckFilled, User, View } from '@element-plus/icons-vue';
import { useStreamStore } from '@/stores/stream';

const props = defineProps({
  host: {
    type: Object,
    required: true
  }
});

const router = useRouter();
const streamStore = useStreamStore();

const isFollowing = ref(false);

const formatNumber = (num) => {
  if (num >= 1000000) {
    return (num / 1000000).toFixed(1) + 'M';
  }
  if (num >= 1000) {
    return (num / 1000).toFixed(1) + 'K';
  }
  return num.toString();
};

const goToHost = () => {
  router.push(`/host/${props.host.host_id}`);
};

const toggleFollow = async () => {
  isFollowing.value = !isFollowing.value;
  await streamStore.toggleFollowHost(props.host.host_id);
};
</script>

<style scoped lang="scss">
.host-card {
  background: white;
  border-radius: 12px;
  padding: 24px;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s;
  border: 1px solid #e0e0e0;

  &:hover {
    transform: translateY(-4px);
    box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1);
  }

  .host-avatar-wrapper {
    position: relative;
    margin-bottom: 16px;

    .live-badge {
      position: absolute;
      bottom: -5px;
      right: -5px;
    }
  }

  .host-info {
    width: 100%;

    .host-name {
      margin: 0 0 8px 0;
      font-size: 18px;
      font-weight: 600;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 4px;
    }

    .host-bio {
      margin: 0 0 16px 0;
      font-size: 13px;
      color: #666;
      height: 36px;
      overflow: hidden;
      text-overflow: ellipsis;
      display: -webkit-box;
      -webkit-line-clamp: 2;
      -webkit-box-orient: vertical;
    }

    .host-stats {
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin-bottom: 16px;

      .stat {
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 4px;
        font-size: 13px;
        color: #666;
      }
    }
  }
}
</style>
```

---

## 🎯 UTILS & HELPERS

### Request Util (utils/request.js)
```javascript
import axios from 'axios';
import { ElMessage } from 'element-plus';
import { useUserStore } from '@/stores/user';
import router from '@/router';

const request = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL || 'http://localhost:8000/api/v1',
  timeout: 30000,
  headers: {
    'Content-Type': 'application/json'
  }
});

// Request interceptor
request.interceptors.request.use(
  (config) => {
    const userStore = useUserStore();
    const token = userStore.token;
    
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }

    // Add device ID
    const deviceId = localStorage.getItem('deviceid') || generateDeviceId();
    config.headers['X-Device-ID'] = deviceId;

    return config;
  },
  (error) => {
    return Promise.reject(error);
  }
);

// Response interceptor
request.interceptors.response.use(
  (response) => {
    const res = response.data;

    // Check API ret code
    if (res.ret !== 0) {
      ElMessage.error(res.message || 'Request failed');
      return Promise.reject(new Error(res.message || 'Request failed'));
    }

    return res;
  },
  (error) => {
    console.error('Request error:', error);

    if (error.response) {
      const status = error.response.status;
      const message = error.response.data?.message || error.message;

      switch (status) {
        case 401:
          ElMessage.error('Please login first');
          const userStore = useUserStore();
          userStore.logout();
          router.push('/login');
          break;
        case 403:
          ElMessage.error('Access denied');
          break;
        case 404:
          ElMessage.error('Resource not found');
          break;
        case 429:
          ElMessage.error('Too many requests, please try again later');
          break;
        case 500:
          ElMessage.error('Server error, please try again later');
          break;
        default:
          ElMessage.error(message);
      }
    } else if (error.request) {
      ElMessage.error('Network error, please check your connection');
    } else {
      ElMessage.error(error.message);
    }

    return Promise.reject(error);
  }
);

function generateDeviceId() {
  const deviceId = 'device_' + Math.random().toString(36).substr(2, 9) + Date.now();
  localStorage.setItem('deviceid', deviceId);
  return deviceId;
}

export default request;
```

---

Total ada 10+ komponen utama yang sudah saya buatkan. Ini adalah fondasi yang solid untuk memulai development!

**Komponen lainnya yang masih perlu dibuat:**
- SearchBox.vue
- NotificationBell.vue
- UserDropdown.vue
- NewsCard.vue
- StreamCard.vue
- ViewerCount.vue
- dan lainnya...

Apakah Anda ingin saya lanjutkan dengan komponen-komponen lainnya atau fokus ke bagian tertentu?
