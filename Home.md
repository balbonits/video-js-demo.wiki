# Video Player Knowledgebase - Complete Index

This wiki serves as the navigation hub and glossary for the comprehensive video player development knowledgebase stored in the repository.

## 📚 Full Documentation Directory

### Knowledge Areas

#### 🖥️ Platform Development
**Repository Path**: `/knowledge/platforms/`

- **Web Browsers** - HTML5 video, Media Source Extensions, Encrypted Media Extensions, Video.js
- **iOS Development** - AVKit, AVFoundation, AVPlayer, SwiftUI video components
- **Android Development** - ExoPlayer Media3, MediaPlayer, VideoView, Jetpack Compose
- **Smart TV Platforms** - Samsung Tizen, LG webOS, Android TV, Apple tvOS, Roku
- **Chromecast** - Receiver apps, Cast SDK, remote control handling
- **Game Consoles** - PlayStation, Xbox, Nintendo Switch integration
- **Desktop Applications** - Electron, native Windows/Mac/Linux

#### 📡 Streaming Protocols
**Repository Path**: `/knowledge/protocols/`

- **HLS (HTTP Live Streaming)** - M3U8 playlists, TS segments, fMP4, Low Latency HLS
- **DASH (Dynamic Adaptive Streaming)** - MPD manifests, segment templates, multi-period
- **WebRTC** - Peer-to-peer, SDP negotiation, ICE/STUN/TURN, simulcast
- **RTMP/RTSP** - Legacy streaming, live ingestion, server integration
- **Progressive Download** - HTTP range requests, partial content
- **SRT/RIST** - Secure Reliable Transport, low latency streaming

#### 🎬 Codecs & Formats
**Repository Path**: `/knowledge/codecs/`

**Video Codecs**:
- **H.264/AVC** - Universal compatibility, baseline/main/high profiles
- **H.265/HEVC** - 4K/8K video, HDR support, 50% better compression
- **VP8/VP9** - Google codecs, YouTube streaming, royalty-free
- **AV1** - Next-gen codec, 30% better than HEVC, Alliance for Open Media

**Audio Codecs**:
- **AAC** - Advanced Audio Coding, standard for streaming
- **MP3** - Legacy support, wide compatibility
- **Opus** - Low latency, voice optimization, WebRTC standard
- **Dolby Digital/Atmos** - Surround sound, spatial audio
- **DTS** - High-quality multi-channel audio

#### 🚀 Features & Capabilities
**Repository Path**: `/knowledge/features/`

- **Analytics & Metrics** - QoE/QoS tracking, engagement metrics, error tracking
- **DRM Protection** - Widevine L1/L2/L3, FairPlay, PlayReady, license servers
- **Live Chat** - WebSocket implementation, presence, moderation, reactions
- **Accessibility** - Captions (WebVTT/TTML), audio descriptions, WCAG compliance
- **Advertising** - VAST/VMAP, client-side (CSAI), server-side (SSAI) ad insertion
- **Thumbnails** - Sprite generation, scrubbing previews, storyboards
- **Multi-language** - Audio tracks, subtitle selection, UI localization

#### 🏗️ Architecture Patterns
**Repository Path**: `/knowledge/architecture/`

- **Plugin Architecture** - Modular design, hot-swappable components
- **Event Systems** - Pub/sub patterns, event bubbling, custom events
- **State Management** - Player state machines, Redux patterns, observables
- **Buffer Management** - Adaptive buffering, memory optimization
- **Error Recovery** - Retry strategies, fallback mechanisms, graceful degradation
- **Performance Optimization** - Lazy loading, code splitting, worker threads
- **Security** - Content protection, token auth, CORS, CSP policies

#### 🧪 Testing Strategies
**Repository Path**: `/knowledge/testing/`

- **Unit Testing** - Component testing, mocking strategies
- **Integration Testing** - API testing, service integration
- **E2E Testing** - Playwright, Selenium, device farms
- **Performance Testing** - Load testing, stress testing, memory profiling
- **Platform Testing** - Device-specific testing, OS compatibility
- **Streaming Testing** - Network simulation, CDN testing, failover

### 📋 Complete Project Blueprints

#### Player Implementations
**Repository Paths**: `/projects/players/`

##### Web Player (`/projects/players/web-player/blueprint.md`)
- Next.js 14 with App Router
- Video.js 8 with custom plugins
- TypeScript, Tailwind CSS
- HLS.js, Dash.js integration
- Analytics, keyboard/gamepad input
- Docker deployment ready

##### iOS Player (`/projects/players/ios-player/blueprint.md`)
- Swift 5.9, iOS 17+
- AVKit with custom controls
- SwiftUI interface
- PiP, AirPlay, SharePlay
- Live streaming with chat
- TestFlight distribution

##### Android Player (`/projects/players/android-player/blueprint.md`)
- Kotlin 1.9, min SDK 24
- ExoPlayer Media3
- Jetpack Compose UI
- Chromecast integration
- Material Design 3
- Google Play ready

#### Backend Services
**Repository Paths**: `/projects/services/`

##### Streaming Service (`/streaming-service/`)
- Node.js/TypeScript
- HLS/DASH generation
- FFmpeg transcoding
- Multi-bitrate encoding
- Thumbnail extraction
- CDN integration

##### Analytics Service (`/analytics-service/`)
- Fastify framework
- ClickHouse time-series
- Kafka streaming
- Real-time dashboards
- Prometheus metrics
- WebSocket updates

##### Chat Service (`/chat-service/`)
- Socket.io WebSockets
- Redis pub/sub
- PostgreSQL persistence
- Rate limiting
- Moderation tools
- Emoji/reactions

##### DRM Service (`/drm-service/`)
- Multi-DRM support
- License generation
- Token validation
- Device registration
- Geo-blocking
- Concurrent limits

### 🚀 Quick Start Tutorials
**Repository Path**: `/quick-starts/`

- [Building Your First Web Player](https://github.com/balbonits/video-js-demo/wiki/tree/master/quick-starts/Building-Your-First-Web-Player.md) - Complete 30-minute tutorial
- iOS Player in 30 Minutes - Swift/AVKit basics (Coming)
- Android Player Guide - ExoPlayer setup (Coming)
- Adding Live Chat - WebSocket integration (Coming)
- Implementing Analytics - Event tracking (Coming)

### 📖 Technical Specifications
**Repository Path**: `/development/`

#### Core Specifications
- [Core Engine Specification](https://github.com/balbonits/video-js-demo/wiki/tree/master/development/Core-Engine-Specification.md) - Plugin system, lifecycle, events
- [Input Framework Specification](https://github.com/balbonits/video-js-demo/wiki/tree/master/development/Input-Framework-Specification.md) - Keyboard, gamepad, touch, remote
- [Progressive Protocol Specification](https://github.com/balbonits/video-js-demo/wiki/tree/master/development/Progressive-Protocol-Specification.md) - HTTP streaming

#### Architecture Documents
- [Backend Services Architecture](https://github.com/balbonits/video-js-demo/wiki/tree/master/architecture/Backend-Services-Architecture.md) - Microservices design
- [Micro-Modular Architecture](https://github.com/balbonits/video-js-demo/wiki/tree/master/architecture/Micro-Modular-Architecture.md) - 86+ module system
- [Module Interfaces](https://github.com/balbonits/video-js-demo/wiki/tree/master/development/Module-Interfaces.md) - TypeScript definitions

### 🔧 References & Tools
**Repository Paths**: `/references/` and `/tools/`

#### API Documentation
- [API Contracts](https://github.com/balbonits/video-js-demo/wiki/tree/master/references/API-Contracts.md) - Complete TypeScript interfaces
- [Event Schemas](https://github.com/balbonits/video-js-demo/wiki/tree/master/references/Event-Schemas.md) - Analytics event definitions
- [Configuration Templates](https://github.com/balbonits/video-js-demo/wiki/tree/master/references/) - Reusable configs
- [Glossary](https://github.com/balbonits/video-js-demo/wiki/tree/master/references/Glossary.md) - A-Z terminology

#### Development Tools
- **Project Initializer** (`/tools/init-project.sh`)
  ```bash
  ./init-project.sh --type=web-player --name=my-app --install
  ```
- **Tool Documentation** (`/tools/README.md`)

### 🎭 Subagent Definitions
**Repository Path**: `/.claude/agents/`

#### Shared Agents (All Projects)
- `code-monkey.md` - Coding, CI/CD, Docker, performance
- `tester.md` - Testing, security auditing, quality assurance
- `product-guy.md` - Documentation, specs, task management
- `api-sdk-expert.md` - External integrations, infrastructure

#### Player-Specific Agents
- `ux-guy.md` - UI/UX design, accessibility, platform UX
- `platform-specialist.md` - Codec expertise, protocol optimization

#### Service-Specific Agents
- `db-manager.md` - Database design, data pipelines, analytics

## 📊 Wiki Pages

### Available Documentation
- [[Home]] - This index page
- [[Product Vision|Product-Vision]] - Strategic overview
- [[Product Strategy|Product-Strategy]] - Implementation approach
- [[Project Requirements|Project-Requirements]] - Detailed specifications
- [[User Vision|User-Vision]] - User experience goals

### Research & Analysis
- [[Video.js Technical Research|videojs-technical-research]] - Framework evaluation
- [[Test Video Sources|test-video-sources]] - Sample content URLs
- [[Free Analytics Tools Guide|free-video-analytics-tools-guide]] - Analytics options

## 🚀 Getting Started

### Option 1: Quick Project Setup
```bash
# Clone the wiki repository
git clone https://github.com/balbonits/video-js-demo.wiki.git

# Navigate to tools
cd video-js-demo.wiki/tools/

# Create a new project
./init-project.sh --type=web-player --name=my-streaming-app --install
```

### Option 2: Manual Blueprint Usage
1. Navigate to `/projects/` in the repository
2. Choose your platform (web-player, ios-player, android-player)
3. Copy the blueprint to your project
4. Follow the setup instructions in CLAUDE.md

### Option 3: Knowledge Exploration
1. Start with `/knowledge/platforms/` for your target platform
2. Learn protocols in `/knowledge/protocols/`
3. Implement features from `/knowledge/features/`
4. Use `/references/` for API documentation

## 📁 Repository Structure

```
video-js-demo.wiki/
├── knowledge/               # Comprehensive guides
│   ├── platforms/          # Platform-specific development
│   ├── protocols/          # Streaming protocol details
│   ├── codecs/            # Video/audio codec information
│   ├── features/          # Feature implementation guides
│   ├── architecture/      # Design patterns
│   └── testing/           # Testing strategies
├── projects/               # Complete project blueprints
│   ├── players/           # Player implementations
│   └── services/          # Backend services
├── quick-starts/          # Step-by-step tutorials
├── references/            # API docs and schemas
├── .claude/agents/        # AI agent definitions
├── tools/                 # Automation scripts
└── development/           # Technical specifications
```

## 🔗 External Resources

### Official Documentation
- [Video.js Documentation](https://videojs.com/guides/)
- [Apple AVKit](https://developer.apple.com/documentation/avkit)
- [Android ExoPlayer](https://developer.android.com/media/media3/exoplayer)
- [MDN Web Video](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video)

### Specifications
- [HLS RFC 8216](https://datatracker.ietf.org/doc/html/rfc8216)
- [DASH ISO/IEC 23009-1](https://www.iso.org/standard/79329.html)
- [WebRTC W3C](https://www.w3.org/TR/webrtc/)

---

**Navigation Note**: GitHub Wiki flattens the file structure. All detailed documentation, blueprints, and code are organized in the repository folders. Use this page as your index to navigate to specific resources in the repository.