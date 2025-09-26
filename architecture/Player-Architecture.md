# Video.js Demo Player Architecture

## Executive Summary

This document outlines the enterprise-grade architecture for a high-performance video player application built with Next.js 14, TypeScript, and Video.js 8. The architecture emphasizes scalability, performance, maintainability, and cross-platform compatibility while following modern web development best practices.

## Table of Contents

1. [System Overview](#system-overview)
2. [Component Architecture](#component-architecture)
3. [State Management](#state-management)
4. [Performance Architecture](#performance-architecture)
5. [Streaming Architecture](#streaming-architecture)
6. [Analytics Pipeline](#analytics-pipeline)
7. [Plugin System](#plugin-system)
8. [Cross-Platform Strategy](#cross-platform-strategy)
9. [API Design](#api-design)
10. [Security Architecture](#security-architecture)
11. [Deployment Architecture](#deployment-architecture)

## System Overview

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web App<br/>Next.js 14]
        MOBILE[Mobile App<br/>React Native]
        TV[Smart TV<br/>WebOS/Tizen]
    end

    subgraph "Shared Core"
        CORE[Video Player Core<br/>Video.js + Plugins]
        STATE[State Manager<br/>Zustand/Jotai]
        ANALYTICS[Analytics Engine]
    end

    subgraph "Backend Services"
        CDN[CDN<br/>CloudFront]
        STREAM[Streaming Server<br/>HLS/DASH]
        API[API Gateway<br/>Next.js API Routes]
        METRICS[Metrics Service<br/>Time Series DB]
    end

    subgraph "Data Layer"
        CACHE[Redis Cache]
        DB[(PostgreSQL)]
        S3[S3 Bucket<br/>Video Storage]
    end

    WEB --> CORE
    MOBILE --> CORE
    TV --> CORE
    CORE --> STATE
    CORE --> ANALYTICS
    CORE --> CDN
    CDN --> STREAM
    ANALYTICS --> API
    API --> METRICS
    API --> CACHE
    API --> DB
    STREAM --> S3
```

### Technology Stack

- **Frontend Framework**: Next.js 14 with App Router
- **Language**: TypeScript 5.x with strict mode
- **Video Player**: Video.js 8 with custom plugins
- **Styling**: Tailwind CSS with component-level CSS modules
- **State Management**: Zustand for global state, Jotai for atomic state
- **Testing**: Jest (unit), Playwright (E2E), Storybook (component)
- **Build Tools**: Turbo for monorepo, SWC for compilation
- **Monitoring**: OpenTelemetry, Prometheus, Grafana

## Component Architecture

### Component Hierarchy

```
src/
├── app/                          # Next.js App Router
│   ├── layout.tsx               # Root layout with providers
│   ├── page.tsx                 # Home page
│   ├── watch/
│   │   └── [id]/
│   │       └── page.tsx         # Video player page
│   └── api/
│       ├── analytics/
│       ├── streaming/
│       └── metrics/
│
├── components/
│   ├── player/
│   │   ├── VideoPlayer.tsx      # Main player wrapper
│   │   ├── PlayerCore.tsx       # Video.js integration
│   │   ├── PlayerControls.tsx   # Custom control bar
│   │   ├── PlayerOverlay.tsx    # Overlays and modals
│   │   └── PlayerContext.tsx    # Player context provider
│   │
│   ├── ui/
│   │   ├── Button/
│   │   ├── Modal/
│   │   └── Toast/
│   │
│   └── features/
│       ├── playlist/
│       ├── recommendations/
│       └── settings/
│
├── lib/
│   ├── player/
│   │   ├── videojs-setup.ts     # Video.js configuration
│   │   ├── player-factory.ts    # Player instance factory
│   │   └── player-events.ts     # Event handling
│   │
│   ├── streaming/
│   │   ├── hls-manager.ts       # HLS stream management
│   │   ├── dash-manager.ts      # DASH stream management
│   │   └── adaptive-bitrate.ts  # ABR logic
│   │
│   └── analytics/
│       ├── collector.ts          # Metrics collection
│       ├── reporter.ts           # Analytics reporting
│       └── performance.ts        # Performance monitoring
│
├── hooks/
│   ├── usePlayer.ts              # Player hook
│   ├── usePlayerState.ts        # Player state hook
│   ├── useAnalytics.ts          # Analytics hook
│   └── useMediaQuery.ts         # Responsive design
│
├── stores/
│   ├── playerStore.ts            # Player state store
│   ├── settingsStore.ts         # User settings
│   └── analyticsStore.ts        # Analytics buffer
│
└── plugins/
    ├── quality-selector/
    ├── thumbnails/
    ├── analytics/
    └── chromecast/
```

### Component Design Principles

```typescript
// Core Player Component with Dependency Injection
interface PlayerConfig {
  autoplay?: boolean;
  muted?: boolean;
  controls?: boolean;
  preload?: 'auto' | 'metadata' | 'none';
  sources: VideoSource[];
  plugins?: PluginConfig[];
}

interface VideoPlayerProps {
  config: PlayerConfig;
  onReady?: (player: VideoJsPlayer) => void;
  onError?: (error: Error) => void;
  onProgress?: (progress: ProgressEvent) => void;
}

// Component with proper separation of concerns
export const VideoPlayer: React.FC<VideoPlayerProps> = ({
  config,
  onReady,
  onError,
  onProgress
}) => {
  const { player, error, loading } = usePlayer(config);
  const analytics = useAnalytics();

  // Effect for analytics tracking
  useEffect(() => {
    if (player) {
      analytics.trackPlayerInit(player);
    }
  }, [player, analytics]);

  return (
    <PlayerProvider value={{ player, config }}>
      <div className="video-player-container">
        <PlayerCore ref={playerRef} />
        <PlayerControls />
        <PlayerOverlay />
        {loading && <LoadingSpinner />}
        {error && <ErrorBoundary error={error} />}
      </div>
    </PlayerProvider>
  );
};
```

## State Management

### State Architecture

```typescript
// Zustand Store for Player State
interface PlayerState {
  // Current state
  isPlaying: boolean;
  currentTime: number;
  duration: number;
  volume: number;
  isMuted: boolean;
  isFullscreen: boolean;
  playbackRate: number;
  quality: QualityLevel;

  // Buffer state
  buffered: TimeRange[];
  isBuffering: boolean;
  bufferHealth: number;

  // Network state
  bandwidth: number;
  latency: number;
  connectionType: string;

  // Actions
  play: () => void;
  pause: () => void;
  seek: (time: number) => void;
  setVolume: (volume: number) => void;
  setQuality: (quality: QualityLevel) => void;
  toggleFullscreen: () => void;
}

// Jotai Atoms for Fine-grained Reactivity
export const currentTimeAtom = atom(0);
export const bufferHealthAtom = atom(0);
export const bitrateAtom = atom(0);
export const droppedFramesAtom = atom(0);

// Derived atoms for computed state
export const playbackHealthAtom = atom((get) => {
  const bufferHealth = get(bufferHealthAtom);
  const bitrate = get(bitrateAtom);
  const droppedFrames = get(droppedFramesAtom);

  return calculatePlaybackHealth({ bufferHealth, bitrate, droppedFrames });
});
```

### State Flow Diagram

```mermaid
stateDiagram-v2
    [*] --> Idle: Initialize
    Idle --> Loading: Load Video
    Loading --> Ready: Video Loaded
    Loading --> Error: Load Failed

    Ready --> Playing: Play
    Playing --> Paused: Pause
    Playing --> Buffering: Buffer Empty
    Buffering --> Playing: Buffer Ready
    Paused --> Playing: Resume

    Playing --> Seeking: Seek
    Paused --> Seeking: Seek
    Seeking --> Playing: Seek Complete
    Seeking --> Paused: Seek Complete

    Playing --> Ended: Video End
    Ended --> Ready: Replay

    Error --> Idle: Reset
```

## Performance Architecture

### Performance Optimization Strategy

```typescript
// 1. Lazy Loading and Code Splitting
const VideoPlayer = dynamic(() => import('@/components/player/VideoPlayer'), {
  ssr: false,
  loading: () => <PlayerSkeleton />
});

// 2. Preloading and Prefetching
class MediaPreloader {
  private cache = new Map<string, Blob>();

  async preloadVideo(url: string, bytes: number = 1024 * 1024) {
    const response = await fetch(url, {
      headers: { 'Range': `bytes=0-${bytes}` }
    });
    const blob = await response.blob();
    this.cache.set(url, blob);
    return blob;
  }

  async prefetchNextVideos(playlist: Video[], currentIndex: number) {
    const prefetchCount = 2;
    const promises = [];

    for (let i = 1; i <= prefetchCount; i++) {
      const nextIndex = currentIndex + i;
      if (nextIndex < playlist.length) {
        promises.push(this.preloadVideo(playlist[nextIndex].url));
      }
    }

    await Promise.allSettled(promises);
  }
}

// 3. Web Workers for Heavy Processing
// analytics-worker.ts
self.addEventListener('message', (event) => {
  const { type, data } = event.data;

  switch (type) {
    case 'PROCESS_METRICS':
      const processed = processMetrics(data);
      self.postMessage({ type: 'METRICS_PROCESSED', data: processed });
      break;
    case 'CALCULATE_QOE':
      const qoe = calculateQoE(data);
      self.postMessage({ type: 'QOE_CALCULATED', data: qoe });
      break;
  }
});

// 4. Performance Monitoring
class PerformanceMonitor {
  private metrics: PerformanceMetrics = {
    startupTime: 0,
    bufferRatio: 0,
    rebufferCount: 0,
    bitrateChanges: 0,
    avgBitrate: 0,
    droppedFrames: 0
  };

  measureStartupTime() {
    const observer = new PerformanceObserver((list) => {
      for (const entry of list.getEntries()) {
        if (entry.name === 'first-frame-rendered') {
          this.metrics.startupTime = entry.duration;
        }
      }
    });

    observer.observe({ entryTypes: ['measure'] });
  }

  trackBufferHealth() {
    return setInterval(() => {
      const video = this.videoElement;
      if (video && video.buffered.length > 0) {
        const bufferEnd = video.buffered.end(video.buffered.length - 1);
        const bufferHealth = bufferEnd - video.currentTime;
        this.metrics.bufferRatio = bufferHealth / video.duration;
      }
    }, 1000);
  }
}
```

### Performance Metrics

```ascii
┌─────────────────────────────────────────────────────────────┐
│                    Performance Dashboard                     │
├─────────────────────────────────────────────────────────────┤
│  Startup Time:     < 1s   ████████░░  80%                  │
│  Time to First Frame: 0.3s                                  │
│  Buffer Ratio:     > 10s  ██████████  100%                 │
│  Rebuffer Rate:    < 1%   ██████████  100%                 │
│  Bitrate Stability: 95%   █████████░  95%                  │
│  Frame Drop Rate:  < 0.1% ██████████  100%                 │
│                                                              │
│  P50 Latency: 12ms   P95 Latency: 45ms   P99 Latency: 89ms │
└─────────────────────────────────────────────────────────────┘
```

## Streaming Architecture

### Adaptive Streaming Implementation

```typescript
// HLS/DASH Manager with ABR
class StreamingManager {
  private hlsInstance: Hls | null = null;
  private dashInstance: dashjs.MediaPlayer | null = null;
  private abrController: ABRController;

  constructor(private video: HTMLVideoElement) {
    this.abrController = new ABRController();
  }

  async loadStream(url: string, type: 'hls' | 'dash' | 'auto') {
    const streamType = type === 'auto' ? this.detectStreamType(url) : type;

    switch (streamType) {
      case 'hls':
        return this.loadHLS(url);
      case 'dash':
        return this.loadDASH(url);
      default:
        return this.loadProgressive(url);
    }
  }

  private loadHLS(url: string) {
    if (Hls.isSupported()) {
      this.hlsInstance = new Hls({
        startLevel: -1, // Auto quality
        maxBufferLength: 30,
        maxMaxBufferLength: 600,
        maxBufferSize: 60 * 1000 * 1000, // 60MB
        enableWorker: true,
        lowLatencyMode: true,
        backBufferLength: 90,
        // Custom ABR controller
        abrController: this.abrController,
        // Network optimization
        manifestLoadingTimeOut: 10000,
        manifestLoadingMaxRetry: 3,
        levelLoadingTimeOut: 10000,
        levelLoadingMaxRetry: 4,
        fragLoadingTimeOut: 20000,
        fragLoadingMaxRetry: 6
      });

      this.hlsInstance.loadSource(url);
      this.hlsInstance.attachMedia(this.video);

      this.setupHLSEventListeners();
    } else if (this.video.canPlayType('application/vnd.apple.mpegurl')) {
      // Native HLS support (Safari)
      this.video.src = url;
    }
  }

  private setupHLSEventListeners() {
    if (!this.hlsInstance) return;

    this.hlsInstance.on(Hls.Events.MANIFEST_PARSED, (event, data) => {
      console.log(`Manifest loaded, ${data.levels.length} quality levels`);
      this.abrController.setLevels(data.levels);
    });

    this.hlsInstance.on(Hls.Events.LEVEL_SWITCHED, (event, data) => {
      console.log(`Quality switched to ${data.level}`);
      this.abrController.onLevelSwitch(data.level);
    });

    this.hlsInstance.on(Hls.Events.FRAG_BUFFERED, (event, data) => {
      this.abrController.onFragmentBuffered(data);
    });

    this.hlsInstance.on(Hls.Events.ERROR, (event, data) => {
      this.handleStreamError(data);
    });
  }
}

// Advanced ABR Controller
class ABRController {
  private bandwidthEstimator: BandwidthEstimator;
  private qualityController: QualityController;
  private bufferManager: BufferManager;

  constructor() {
    this.bandwidthEstimator = new BandwidthEstimator();
    this.qualityController = new QualityController();
    this.bufferManager = new BufferManager();
  }

  selectQualityLevel(
    levels: QualityLevel[],
    currentLevel: number,
    bufferHealth: number,
    bandwidth: number
  ): number {
    // Advanced ABR algorithm considering multiple factors
    const factors = {
      bandwidth: this.bandwidthEstimator.getSmoothedBandwidth(),
      bufferHealth: this.bufferManager.getBufferHealth(),
      cpuLoad: this.getCPULoad(),
      droppedFrames: this.getDroppedFrameRatio(),
      viewportSize: this.getViewportSize(),
      devicePixelRatio: window.devicePixelRatio,
      connectionType: this.getConnectionType()
    };

    // Calculate quality score for each level
    const scores = levels.map((level, index) => {
      let score = 0;

      // Bandwidth score (most important)
      const bandwidthRatio = level.bitrate / factors.bandwidth;
      score += bandwidthRatio <= 0.8 ? 100 : Math.max(0, 100 - (bandwidthRatio - 0.8) * 200);

      // Buffer health score
      score += factors.bufferHealth > 10 ? 50 : factors.bufferHealth * 5;

      // CPU load penalty
      score -= factors.cpuLoad > 80 ? (factors.cpuLoad - 80) : 0;

      // Dropped frames penalty
      score -= factors.droppedFrames * 100;

      // Resolution match bonus
      const resolutionMatch = this.calculateResolutionMatch(level, factors.viewportSize);
      score += resolutionMatch * 20;

      // Stability bonus (prefer current level)
      if (index === currentLevel) {
        score += 10;
      }

      return { index, score, level };
    });

    // Select best quality
    scores.sort((a, b) => b.score - a.score);
    return scores[0].index;
  }
}
```

### Streaming Architecture Diagram

```mermaid
graph LR
    subgraph "Content Delivery"
        ORIGIN[Origin Server]
        CDN1[CDN Edge 1]
        CDN2[CDN Edge 2]
        CDN3[CDN Edge 3]
    end

    subgraph "Streaming Protocol"
        HLS[HLS Segments]
        DASH[DASH Segments]
        MANIFEST[Manifest Files]
    end

    subgraph "Client Player"
        PARSER[Manifest Parser]
        ABR[ABR Controller]
        BUFFER[Buffer Manager]
        DECODER[Video Decoder]
        RENDER[Renderer]
    end

    ORIGIN --> CDN1
    ORIGIN --> CDN2
    ORIGIN --> CDN3

    CDN1 --> HLS
    CDN2 --> DASH
    CDN3 --> MANIFEST

    MANIFEST --> PARSER
    HLS --> BUFFER
    DASH --> BUFFER

    PARSER --> ABR
    ABR --> BUFFER
    BUFFER --> DECODER
    DECODER --> RENDER
```

## Analytics Pipeline

### Analytics Architecture

```typescript
// Real-time Analytics Collection
class AnalyticsCollector {
  private eventQueue: AnalyticsEvent[] = [];
  private batchSize = 100;
  private flushInterval = 5000; // 5 seconds
  private worker: Worker;

  constructor() {
    this.worker = new Worker('/workers/analytics.worker.js');
    this.startBatchProcessor();
  }

  // Core events to track
  trackEvent(event: AnalyticsEvent) {
    const enrichedEvent = {
      ...event,
      timestamp: Date.now(),
      sessionId: this.sessionId,
      userId: this.userId,
      deviceInfo: this.getDeviceInfo(),
      networkInfo: this.getNetworkInfo(),
      playerInfo: this.getPlayerInfo()
    };

    this.eventQueue.push(enrichedEvent);

    if (this.eventQueue.length >= this.batchSize) {
      this.flush();
    }
  }

  // Quality of Experience (QoE) metrics
  calculateQoE(): QoEMetrics {
    return {
      startupTime: this.getStartupTime(),
      rebufferRatio: this.getRebufferRatio(),
      bitrateWeightedAverage: this.getWeightedAverageBitrate(),
      resolutionWeightedAverage: this.getWeightedAverageResolution(),
      frameDropRate: this.getFrameDropRate(),
      averageBufferHealth: this.getAverageBufferHealth(),
      seekLatency: this.getSeekLatency(),
      errorRate: this.getErrorRate(),
      engagementScore: this.calculateEngagementScore()
    };
  }

  // Advanced metrics
  trackViewerJourney() {
    return {
      entryPoint: document.referrer,
      discoveryMethod: this.getDiscoveryMethod(),
      interactionPath: this.interactionHistory,
      contentPreferences: this.analyzeContentPreferences(),
      viewingPatterns: this.analyzeViewingPatterns(),
      deviceTransitions: this.trackDeviceTransitions(),
      socialInteractions: this.trackSocialInteractions()
    };
  }
}

// Performance Analytics
interface PerformanceMetrics {
  // Network metrics
  bandwidth: number;
  latency: number;
  packetLoss: number;
  jitter: number;

  // Playback metrics
  startupTime: number;
  seekTime: number;
  rebufferCount: number;
  rebufferDuration: number;
  stallCount: number;
  stallDuration: number;

  // Quality metrics
  bitrateChanges: number;
  averageBitrate: number;
  timeAtQuality: Record<string, number>;

  // Rendering metrics
  droppedFrames: number;
  decodedFrames: number;
  presentedFrames: number;
  fps: number;

  // Engagement metrics
  playDuration: number;
  pauseDuration: number;
  completionRate: number;
  seekEvents: number;
  volumeChanges: number;
  fullscreenTime: number;
}
```

### Analytics Pipeline Flow

```ascii
┌─────────────┐     ┌──────────────┐     ┌──────────────┐
│   Player    │────▶│  Collector   │────▶│   Worker     │
│   Events    │     │   (Client)   │     │  (Process)   │
└─────────────┘     └──────────────┘     └──────────────┘
                            │                     │
                            ▼                     ▼
                    ┌──────────────┐     ┌──────────────┐
                    │  Event Queue │     │  Batch API   │
                    │   (Buffer)   │     │   (Upload)   │
                    └──────────────┘     └──────────────┘
                                                 │
                    ┌────────────────────────────┼────────────────────────┐
                    ▼                            ▼                        ▼
            ┌──────────────┐          ┌──────────────┐         ┌──────────────┐
            │  Time Series │          │   Real-time  │         │   Warehouse  │
            │   Database   │          │   Analytics  │         │  (BigQuery)  │
            └──────────────┘          └──────────────┘         └──────────────┘
                    │                          │                         │
                    ▼                          ▼                         ▼
            ┌──────────────┐          ┌──────────────┐         ┌──────────────┐
            │   Grafana    │          │   Dashboard  │         │   Reports    │
            │  Monitoring  │          │  (Real-time) │         │  (Business)  │
            └──────────────┘          └──────────────┘         └──────────────┘
```

## Plugin System

### Plugin Architecture

```typescript
// Plugin Interface
interface VideoJsPlugin {
  name: string;
  version: string;
  init: (player: VideoJsPlayer, options: any) => void;
  dispose: () => void;
  dependencies?: string[];
}

// Plugin Manager
class PluginManager {
  private plugins = new Map<string, VideoJsPlugin>();
  private loadedPlugins = new Set<string>();

  register(plugin: VideoJsPlugin) {
    this.plugins.set(plugin.name, plugin);
  }

  async load(pluginName: string, player: VideoJsPlayer, options: any) {
    const plugin = this.plugins.get(pluginName);

    if (!plugin) {
      throw new Error(`Plugin ${pluginName} not found`);
    }

    // Load dependencies first
    if (plugin.dependencies) {
      await Promise.all(
        plugin.dependencies.map(dep => this.load(dep, player, {}))
      );
    }

    // Initialize plugin
    plugin.init(player, options);
    this.loadedPlugins.add(pluginName);
  }

  dispose(pluginName: string) {
    const plugin = this.plugins.get(pluginName);
    if (plugin && this.loadedPlugins.has(pluginName)) {
      plugin.dispose();
      this.loadedPlugins.delete(pluginName);
    }
  }
}

// Example: Quality Selector Plugin
const qualitySelectorPlugin: VideoJsPlugin = {
  name: 'qualitySelector',
  version: '1.0.0',

  init(player, options) {
    const qualityLevels = player.qualityLevels();

    // Create UI component
    const MenuButton = videojs.getComponent('MenuButton');
    const QualityMenuButton = videojs.extend(MenuButton, {
      constructor: function(player, options) {
        MenuButton.call(this, player, options);
        this.controlText('Quality');

        qualityLevels.on('addqualitylevel', () => {
          this.update();
        });

        qualityLevels.on('change', () => {
          this.updateSelection();
        });
      },

      createItems() {
        const items = [];

        for (let i = 0; i < qualityLevels.length; i++) {
          const quality = qualityLevels[i];
          items.push(new QualityMenuItem(this.player(), {
            label: `${quality.height}p`,
            value: i,
            selected: quality.enabled
          }));
        }

        return items;
      }
    });

    // Register and add to control bar
    videojs.registerComponent('QualityMenuButton', QualityMenuButton);
    player.controlBar.addChild('QualityMenuButton');
  },

  dispose() {
    // Cleanup
  }
};

// Example: Analytics Plugin
const analyticsPlugin: VideoJsPlugin = {
  name: 'analytics',
  version: '2.0.0',
  dependencies: ['performance'],

  init(player, options) {
    const analytics = new AnalyticsCollector(options);

    // Track all player events
    const events = [
      'loadstart', 'loadedmetadata', 'loadeddata', 'canplay',
      'play', 'pause', 'ended', 'error', 'waiting',
      'seeking', 'seeked', 'timeupdate', 'volumechange',
      'fullscreenchange', 'qualitychange'
    ];

    events.forEach(event => {
      player.on(event, (e) => {
        analytics.trackEvent({
          type: event,
          data: this.extractEventData(e, player)
        });
      });
    });

    // Track performance metrics
    setInterval(() => {
      if (player.readyState() > 0) {
        analytics.trackPerformance({
          buffered: player.bufferedPercent(),
          currentTime: player.currentTime(),
          duration: player.duration(),
          networkState: player.networkState(),
          readyState: player.readyState(),
          playbackRate: player.playbackRate()
        });
      }
    }, 1000);
  },

  dispose() {
    // Cleanup intervals and listeners
  }
};
```

## Cross-Platform Strategy

### Shared Core Architecture

```typescript
// packages/core/src/player/
export abstract class BasePlayer {
  protected config: PlayerConfig;
  protected state: PlayerState;
  protected analytics: AnalyticsCollector;

  abstract initialize(): Promise<void>;
  abstract play(): Promise<void>;
  abstract pause(): void;
  abstract seek(time: number): void;
  abstract dispose(): void;

  // Shared logic
  protected setupEventHandlers() {
    // Common event handling
  }

  protected trackAnalytics(event: string, data: any) {
    this.analytics.trackEvent({ type: event, data });
  }
}

// Web implementation
export class WebPlayer extends BasePlayer {
  private videojs: VideoJsPlayer;

  async initialize() {
    this.videojs = videojs(this.element, this.config);
    this.setupEventHandlers();
  }

  async play() {
    await this.videojs.play();
    this.trackAnalytics('play', { timestamp: Date.now() });
  }
}

// React Native implementation
export class NativePlayer extends BasePlayer {
  private nativeRef: any;

  async initialize() {
    // React Native Video setup
  }

  async play() {
    this.nativeRef.play();
    this.trackAnalytics('play', { timestamp: Date.now() });
  }
}

// TV implementation
export class TVPlayer extends BasePlayer {
  private tvSDK: any;

  async initialize() {
    // Smart TV SDK setup
  }

  async play() {
    this.tvSDK.play();
    this.trackAnalytics('play', { timestamp: Date.now() });
  }
}
```

### Platform-Specific Adapters

```typescript
// Platform detection and adapter selection
class PlayerFactory {
  static create(config: PlayerConfig): BasePlayer {
    const platform = this.detectPlatform();

    switch (platform) {
      case 'web':
        return new WebPlayer(config);
      case 'ios':
      case 'android':
        return new NativePlayer(config);
      case 'webos':
      case 'tizen':
      case 'roku':
        return new TVPlayer(config);
      default:
        return new WebPlayer(config);
    }
  }

  private static detectPlatform(): Platform {
    if (typeof window === 'undefined') {
      return 'node';
    }

    const userAgent = window.navigator.userAgent.toLowerCase();

    // TV platforms
    if (userAgent.includes('webos')) return 'webos';
    if (userAgent.includes('tizen')) return 'tizen';
    if (userAgent.includes('roku')) return 'roku';

    // Mobile platforms
    if (/iphone|ipad|ipod/.test(userAgent)) return 'ios';
    if (/android/.test(userAgent)) return 'android';

    // Default to web
    return 'web';
  }
}
```

### Cross-Platform Project Structure

```
video-player-monorepo/
├── packages/
│   ├── core/                    # Shared business logic
│   │   ├── src/
│   │   │   ├── player/
│   │   │   ├── analytics/
│   │   │   ├── streaming/
│   │   │   └── utils/
│   │   └── package.json
│   │
│   ├── web/                     # Next.js web app
│   │   ├── src/
│   │   ├── public/
│   │   └── package.json
│   │
│   ├── mobile/                  # React Native app
│   │   ├── src/
│   │   ├── ios/
│   │   ├── android/
│   │   └── package.json
│   │
│   └── tv/                      # Smart TV apps
│       ├── webos/
│       ├── tizen/
│       └── roku/
│
├── shared/
│   ├── ui-components/           # Shared UI components
│   ├── styles/                  # Shared styles
│   └── assets/                  # Shared assets
│
├── tools/
│   ├── build/                   # Build scripts
│   ├── test/                    # Test utilities
│   └── deploy/                  # Deployment scripts
│
├── turbo.json                   # Turbo configuration
├── package.json
└── lerna.json                   # Lerna configuration
```

## API Design

### RESTful API Structure

```typescript
// API Routes Structure (Next.js App Router)
// app/api/v1/

// Player Configuration API
export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);
  const playerId = searchParams.get('playerId');

  const config = await getPlayerConfig(playerId);

  return NextResponse.json({
    success: true,
    data: config,
    timestamp: Date.now()
  });
}

// Analytics Ingestion API
export async function POST(request: Request) {
  const events = await request.json();

  // Validate events
  const validatedEvents = validateAnalyticsEvents(events);

  // Process in background
  await analyticsQueue.push(validatedEvents);

  return NextResponse.json({
    success: true,
    accepted: validatedEvents.length,
    timestamp: Date.now()
  });
}

// Streaming Manifest API
export async function GET(request: Request) {
  const { videoId, quality, format } = await request.json();

  const manifest = await generateManifest({
    videoId,
    quality: quality || 'auto',
    format: format || 'hls'
  });

  // Set appropriate cache headers
  const response = NextResponse.json(manifest);
  response.headers.set('Cache-Control', 'public, max-age=300');
  response.headers.set('CDN-Cache-Control', 'max-age=3600');

  return response;
}
```

### GraphQL API Schema

```graphql
type Player {
  id: ID!
  config: PlayerConfig!
  state: PlayerState!
  analytics: PlayerAnalytics!
  playlist: Playlist
}

type PlayerConfig {
  autoplay: Boolean
  muted: Boolean
  controls: Boolean
  preload: PreloadType
  sources: [VideoSource!]!
  plugins: [PluginConfig!]
  theme: ThemeConfig
}

type PlayerState {
  isPlaying: Boolean!
  currentTime: Float!
  duration: Float!
  volume: Float!
  quality: QualityLevel!
  buffered: [TimeRange!]!
}

type PlayerAnalytics {
  sessionId: ID!
  qoe: QoEMetrics!
  performance: PerformanceMetrics!
  engagement: EngagementMetrics!
}

type Query {
  player(id: ID!): Player
  players(filter: PlayerFilter): [Player!]!
  analytics(playerId: ID!, timeRange: TimeRange!): PlayerAnalytics!
}

type Mutation {
  createPlayer(config: PlayerConfigInput!): Player!
  updatePlayerConfig(id: ID!, config: PlayerConfigInput!): Player!
  trackEvent(playerId: ID!, event: EventInput!): Boolean!
}

type Subscription {
  playerStateChanged(playerId: ID!): PlayerState!
  analyticsUpdate(playerId: ID!): PlayerAnalytics!
}
```

## Security Architecture

### Security Measures

```typescript
// DRM Integration
class DRMManager {
  private licenseServers = {
    widevine: process.env.WIDEVINE_LICENSE_SERVER,
    playready: process.env.PLAYREADY_LICENSE_SERVER,
    fairplay: process.env.FAIRPLAY_LICENSE_SERVER
  };

  async setupDRM(video: HTMLVideoElement, keySystem: string) {
    const config = {
      audioRobustness: 'SW_SECURE_CRYPTO',
      videoRobustness: 'SW_SECURE_DECODE',
      persistentState: 'optional',
      sessionTypes: ['temporary'],
      initDataTypes: ['cenc', 'webm', 'keyids']
    };

    try {
      const access = await navigator.requestMediaKeySystemAccess(
        keySystem,
        [{ initDataTypes: config.initDataTypes, ...config }]
      );

      const mediaKeys = await access.createMediaKeys();
      await video.setMediaKeys(mediaKeys);

      video.addEventListener('encrypted', (event) => {
        this.handleEncrypted(event, mediaKeys);
      });
    } catch (error) {
      console.error('DRM setup failed:', error);
      throw new DRMError('Failed to initialize DRM', error);
    }
  }

  private async handleEncrypted(event: MediaEncryptedEvent, mediaKeys: MediaKeys) {
    const session = mediaKeys.createSession();

    session.addEventListener('message', async (event) => {
      const license = await this.fetchLicense(event.message);
      await session.update(license);
    });

    await session.generateRequest(event.initDataType, event.initData);
  }

  private async fetchLicense(message: ArrayBuffer): Promise<ArrayBuffer> {
    const response = await fetch(this.licenseServers.widevine, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/octet-stream',
        'X-License-Token': await this.getLicenseToken()
      },
      body: message
    });

    if (!response.ok) {
      throw new DRMError('License fetch failed');
    }

    return response.arrayBuffer();
  }
}

// Content Security Policy
const cspHeaders = {
  'Content-Security-Policy': `
    default-src 'self';
    script-src 'self' 'unsafe-inline' 'unsafe-eval' https://cdn.jsdelivr.net;
    style-src 'self' 'unsafe-inline';
    media-src 'self' blob: https://*.cloudfront.net;
    connect-src 'self' https://api.example.com wss://stream.example.com;
    img-src 'self' data: https:;
    font-src 'self' data:;
    object-src 'none';
    base-uri 'self';
    form-action 'self';
    frame-ancestors 'none';
    upgrade-insecure-requests;
  `.replace(/\s+/g, ' ').trim()
};

// Authentication & Authorization
class AuthManager {
  private tokenStorage: TokenStorage;
  private refreshTimer: NodeJS.Timeout | null = null;

  async authenticate(credentials: Credentials): Promise<AuthToken> {
    const response = await fetch('/api/auth/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(credentials),
      credentials: 'include'
    });

    if (!response.ok) {
      throw new AuthError('Authentication failed');
    }

    const { token, refreshToken, expiresIn } = await response.json();

    this.tokenStorage.setTokens({ token, refreshToken });
    this.scheduleTokenRefresh(expiresIn);

    return token;
  }

  async authorizePlayback(videoId: string): Promise<PlaybackToken> {
    const token = await this.getValidToken();

    const response = await fetch(`/api/playback/authorize/${videoId}`, {
      headers: {
        'Authorization': `Bearer ${token}`,
        'X-Device-Id': this.getDeviceId(),
        'X-Session-Id': this.getSessionId()
      }
    });

    if (!response.ok) {
      throw new AuthError('Playback authorization failed');
    }

    return response.json();
  }
}
```

## Deployment Architecture

### Infrastructure as Code

```yaml
# kubernetes/player-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: video-player-app
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: video-player
  template:
    metadata:
      labels:
        app: video-player
    spec:
      containers:
      - name: nextjs-app
        image: video-player:latest
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: production
        - name: ANALYTICS_ENDPOINT
          valueFrom:
            secretKeyRef:
              name: player-secrets
              key: analytics-endpoint
        resources:
          requests:
            memory: "256Mi"
            cpu: "100m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /api/health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /api/ready
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5

---
apiVersion: v1
kind: Service
metadata:
  name: video-player-service
  namespace: production
spec:
  selector:
    app: video-player
  ports:
  - port: 80
    targetPort: 3000
  type: LoadBalancer

---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: video-player-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: video-player-app
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### CI/CD Pipeline

```yaml
# .github/workflows/deploy.yml
name: Deploy Video Player

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: |
          npm run test:unit
          npm run test:integration
          npm run test:e2e

      - name: Run performance tests
        run: npm run test:performance

      - name: Upload coverage
        uses: codecov/codecov-action@v3

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Build Docker image
        run: |
          docker build -t video-player:${{ github.sha }} .
          docker tag video-player:${{ github.sha }} video-player:latest

      - name: Push to registry
        run: |
          echo ${{ secrets.DOCKER_PASSWORD }} | docker login -u ${{ secrets.DOCKER_USERNAME }} --password-stdin
          docker push video-player:${{ github.sha }}
          docker push video-player:latest

  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Deploy to Kubernetes
        run: |
          kubectl set image deployment/video-player-app \
            nextjs-app=video-player:${{ github.sha }} \
            -n production

          kubectl rollout status deployment/video-player-app -n production

      - name: Run smoke tests
        run: npm run test:smoke

      - name: Update CDN
        run: |
          aws cloudfront create-invalidation \
            --distribution-id ${{ secrets.CF_DISTRIBUTION_ID }} \
            --paths "/*"
```

## Scalability Patterns

### Horizontal Scaling Strategy

```typescript
// Load balancing with consistent hashing
class LoadBalancer {
  private nodes: ServerNode[] = [];
  private hashRing: ConsistentHashRing;

  constructor() {
    this.hashRing = new ConsistentHashRing();
  }

  addNode(node: ServerNode) {
    this.nodes.push(node);
    this.hashRing.addNode(node.id, node.weight);
  }

  removeNode(nodeId: string) {
    this.nodes = this.nodes.filter(n => n.id !== nodeId);
    this.hashRing.removeNode(nodeId);
  }

  selectNode(key: string): ServerNode {
    const nodeId = this.hashRing.getNode(key);
    return this.nodes.find(n => n.id === nodeId)!;
  }
}

// Caching strategy
class CacheManager {
  private l1Cache: LRUCache; // In-memory
  private l2Cache: RedisCache; // Redis
  private l3Cache: CDNCache; // CloudFront

  async get(key: string): Promise<any> {
    // Check L1
    let value = this.l1Cache.get(key);
    if (value) return value;

    // Check L2
    value = await this.l2Cache.get(key);
    if (value) {
      this.l1Cache.set(key, value);
      return value;
    }

    // Check L3
    value = await this.l3Cache.get(key);
    if (value) {
      await this.l2Cache.set(key, value);
      this.l1Cache.set(key, value);
      return value;
    }

    return null;
  }

  async set(key: string, value: any, ttl?: number) {
    // Write-through caching
    await Promise.all([
      this.l1Cache.set(key, value, ttl),
      this.l2Cache.set(key, value, ttl),
      this.l3Cache.set(key, value, ttl)
    ]);
  }
}
```

## Monitoring and Observability

### Comprehensive Monitoring Stack

```typescript
// OpenTelemetry setup
import { NodeSDK } from '@opentelemetry/sdk-node';
import { PrometheusExporter } from '@opentelemetry/exporter-prometheus';
import { JaegerExporter } from '@opentelemetry/exporter-jaeger';

const sdk = new NodeSDK({
  serviceName: 'video-player-service',
  traceExporter: new JaegerExporter({
    endpoint: 'http://jaeger:14268/api/traces',
  }),
  metricExporter: new PrometheusExporter({
    port: 9090,
  }),
});

// Custom metrics
class MetricsCollector {
  private metrics = {
    playbackStarts: new Counter('playback_starts_total'),
    bufferEvents: new Counter('buffer_events_total'),
    errors: new Counter('player_errors_total'),
    latency: new Histogram('playback_latency_seconds'),
    activeViewers: new Gauge('active_viewers'),
    bandwidth: new Histogram('bandwidth_bytes_per_second'),
    qoe: new Gauge('quality_of_experience_score')
  };

  recordPlaybackStart() {
    this.metrics.playbackStarts.inc();
    this.metrics.activeViewers.inc();
  }

  recordBufferEvent(duration: number) {
    this.metrics.bufferEvents.inc();
    this.metrics.latency.observe(duration);
  }

  recordError(type: string) {
    this.metrics.errors.inc({ type });
  }

  updateQoE(score: number) {
    this.metrics.qoe.set(score);
  }
}
```

## Conclusion

This architecture provides a robust, scalable, and maintainable foundation for an enterprise-grade video player application. Key strengths include:

1. **Modularity**: Clean separation of concerns with well-defined interfaces
2. **Performance**: Multiple optimization layers from CDN to client-side caching
3. **Scalability**: Horizontal scaling patterns with proper load balancing
4. **Observability**: Comprehensive monitoring and analytics pipeline
5. **Cross-platform**: Shared core with platform-specific adapters
6. **Security**: DRM support, authentication, and content protection
7. **Developer Experience**: Well-structured codebase with clear patterns

The architecture is designed to handle millions of concurrent users while maintaining sub-second startup times and high-quality playback experiences across all platforms.

## References

- [Video.js Documentation](https://docs.videojs.com/)
- [HLS.js Documentation](https://github.com/video-dev/hls.js)
- [DASH Industry Forum](https://dashif.org/)
- [Web Media API](https://www.w3.org/TR/media-source/)
- [Next.js Documentation](https://nextjs.org/docs)
- [OpenTelemetry](https://opentelemetry.io/)