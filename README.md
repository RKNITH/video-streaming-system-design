================================================================================
       VIDEO STREAMING PLATFORM - COMPLETE SYSTEM DESIGN
       (YouTube / Netflix Style)
       From Basic to Advanced Level
================================================================================

TABLE OF CONTENTS
-----------------
1.  Introduction & Requirements
2.  High-Level Architecture
3.  Core Components
4.  Database Design
5.  Video Upload Pipeline
6.  Video Processing & Transcoding
7.  Content Delivery Network (CDN)
8.  Video Streaming (Adaptive Bitrate)
9.  Search & Recommendation System
10. Authentication & Authorization
11. Notification System
12. Analytics & Monitoring
13. Scalability & Load Balancing
14. Caching Strategy
15. Security
16. Fault Tolerance & Disaster Recovery
17. Cost Optimization
18. Advanced Topics
19. Capacity Estimation
20. Summary & Architecture Diagram (Text)

================================================================================
1. INTRODUCTION & REQUIREMENTS
================================================================================

WHAT ARE WE BUILDING?
A large-scale video streaming platform similar to YouTube or Netflix where users
can upload, process, store, and stream video content globally to millions of
concurrent users.

FUNCTIONAL REQUIREMENTS (What the system must do)
--------------------------------------------------
- Users can register, login, and manage their profiles
- Users can upload videos (any format, any size)
- System processes and transcodes videos into multiple resolutions
  (144p, 240p, 360p, 480p, 720p, 1080p, 4K)
- Users can stream videos with adaptive bitrate (quality adjusts automatically)
- Users can search for videos by title, tags, description
- Users can like, comment, share, and subscribe
- Platform recommends videos based on user behavior
- Live streaming support
- Content creator dashboard with analytics
- Download for offline viewing (Netflix-style)
- Subtitles and closed captions support
- Multi-language support
- Parental controls and content ratings

NON-FUNCTIONAL REQUIREMENTS (How well the system must do it)
-------------------------------------------------------------
- High Availability: 99.99% uptime (less than 1 hour downtime per year)
- Low Latency: Video should start playing within 2-3 seconds
- High Scalability: Support 1 billion+ users, millions of concurrent streams
- Durability: No video data loss ever
- Consistency: Metadata consistent across all regions
- Fault Tolerance: System works even if multiple servers fail
- Security: DRM (Digital Rights Management), encryption, anti-piracy

SCALE ASSUMPTIONS (YouTube-like)
---------------------------------
- 2 billion registered users
- 500 million daily active users
- 500 hours of video uploaded every minute
- 1 billion hours of video watched every day
- Average video size: 500 MB (before transcoding)
- Peak concurrent users: 50 million
- Read-to-Write ratio: 200:1 (mostly reads/views)

================================================================================
2. HIGH-LEVEL ARCHITECTURE
================================================================================

The platform is split into multiple independent services (Microservices Architecture).

MAIN LAYERS:
------------

CLIENT LAYER
  |-- Web Browser (React/Angular)
  |-- Mobile Apps (iOS, Android)
  |-- Smart TV Apps
  |-- Desktop Apps

          |
          v

API GATEWAY LAYER
  |-- Single entry point for all clients
  |-- Handles routing, rate limiting, authentication
  |-- Load balances across backend services

          |
          v

MICROSERVICES LAYER
  |-- User Service
  |-- Video Upload Service
  |-- Video Processing Service
  |-- Video Streaming Service
  |-- Search Service
  |-- Recommendation Service
  |-- Comment & Reaction Service
  |-- Notification Service
  |-- Analytics Service
  |-- Subscription Service
  |-- Payment Service (for premium)

          |
          v

DATA LAYER
  |-- Relational DB (PostgreSQL) - users, metadata
  |-- NoSQL DB (Cassandra) - comments, activity logs
  |-- Cache (Redis) - sessions, hot data
  |-- Search Engine (Elasticsearch) - video search
  |-- Object Storage (S3/GCS) - raw & processed videos
  |-- Message Queue (Kafka) - async communication

          |
          v

CDN LAYER
  |-- Cloudflare / Akamai / AWS CloudFront
  |-- Edge servers in 100+ locations worldwide
  |-- Serves video chunks close to the user

================================================================================
3. CORE COMPONENTS
================================================================================

3.1 API GATEWAY
---------------
The API Gateway is the front door of the entire platform.

Responsibilities:
- Route requests to the correct microservice
- Authenticate and authorize requests (JWT token validation)
- Rate limiting: Limit requests per user/IP (e.g., 1000 req/min)
- SSL termination: Decrypts HTTPS traffic
- Request logging and monitoring
- Load balancing incoming traffic
- Response caching for common requests
- API versioning (/api/v1/, /api/v2/)

Technology: Kong, NGINX, AWS API Gateway, or custom-built

Rate Limiting Strategy:
- Anonymous users: 100 requests/min
- Authenticated users: 1000 requests/min
- Premium users: 5000 requests/min
- Upload endpoints: 10 requests/min

3.2 USER SERVICE
----------------
Handles everything related to users.

Responsibilities:
- User registration and login
- Profile management (avatar, bio, channel info)
- Subscription management (who follows whom)
- Authentication token generation (JWT)
- OAuth integration (Google, Facebook, Apple login)
- Password hashing and reset flows

Database: PostgreSQL (relational, ACID compliant)
Cache: Redis (store sessions, frequently accessed profiles)

User Table Schema:
  user_id (UUID, Primary Key)
  username (VARCHAR, unique)
  email (VARCHAR, unique)
  password_hash (VARCHAR)
  profile_picture_url (VARCHAR)
  channel_name (VARCHAR)
  subscriber_count (BIGINT)
  created_at (TIMESTAMP)
  last_login (TIMESTAMP)
  country (VARCHAR)
  is_verified (BOOLEAN)
  account_type (ENUM: free, premium, creator)

3.3 VIDEO SERVICE
-----------------
Handles video metadata and CRUD operations.

Video Table Schema:
  video_id (UUID, Primary Key)
  uploader_user_id (UUID, Foreign Key)
  title (VARCHAR 200)
  description (TEXT)
  tags (ARRAY of VARCHAR)
  category (VARCHAR)
  status (ENUM: uploading, processing, published, failed, deleted)
  visibility (ENUM: public, private, unlisted)
  duration_seconds (INT)
  thumbnail_url (VARCHAR)
  view_count (BIGINT)
  like_count (BIGINT)
  dislike_count (BIGINT)
  comment_count (BIGINT)
  original_file_path (VARCHAR)
  processed_files (JSONB) -- stores all resolution URLs
  upload_size_bytes (BIGINT)
  created_at (TIMESTAMP)
  published_at (TIMESTAMP)
  language (VARCHAR)
  is_age_restricted (BOOLEAN)
  is_monetized (BOOLEAN)

================================================================================
4. DATABASE DESIGN
================================================================================

WHICH DATABASE FOR WHAT - DETAILED BREAKDOWN

4.1 PostgreSQL (Relational Database)
--------------------------------------
Used for: Users, Videos metadata, Subscriptions, Playlists, Payments

Why PostgreSQL?
- Strong ACID transactions
- Complex queries with JOINs
- Data integrity and foreign keys
- Good for structured, relational data

Tables:
  users
  videos
  playlists
  playlist_videos
  subscriptions (follower_id, followee_id, subscribed_at)
  payments
  creator_analytics

Sharding Strategy:
- Shard by user_id using consistent hashing
- Each shard handles a range of user IDs
- Use a shard manager to route queries

4.2 Apache Cassandra (NoSQL - Wide Column Store)
-------------------------------------------------
Used for: Comments, Video views, Watch history, Likes, User activity logs

Why Cassandra?
- Handles billions of writes per day
- Horizontally scalable
- High availability with no single point of failure
- Perfect for time-series and high-write workloads
- Eventual consistency is acceptable for comments/likes

Comments Table (Cassandra):
  video_id (Partition Key)
  comment_id (Clustering Key, TimeUUID)
  user_id
  comment_text
  like_count
  created_at
  is_deleted

Watch History Table:
  user_id (Partition Key)
  watched_at (Clustering Key)
  video_id
  watch_duration_seconds
  completion_percentage

4.3 Redis (In-Memory Cache)
----------------------------
Used for:
- Session tokens and JWT cache
- Video view counters (increment in Redis, batch flush to DB)
- Trending videos list
- Rate limiting counters
- Hot video metadata cache
- Subscription feed cache

View Count Strategy:
  - User watches video → increment Redis counter video:view:{video_id}
  - Every 5 minutes → batch job reads Redis counters → updates PostgreSQL
  - This avoids millions of individual DB writes

4.4 Elasticsearch
------------------
Used for: Full-text video search, autocomplete, tag-based search

Index structure for videos:
  video_id
  title (analyzed)
  description (analyzed)
  tags (keyword array)
  uploader_channel_name
  category
  view_count
  published_at
  duration
  language
  thumbnail_url

Search features:
- Full-text search with ranking
- Autocomplete suggestions
- Filter by duration, date, category
- Search by channel name
- Fuzzy matching (handles typos)
- Boosting popular videos in results

Sync Strategy:
  PostgreSQL (source of truth) → Change Data Capture (CDC) with Debezium
  → Kafka → Elasticsearch consumer updates index

4.5 Object Storage (Amazon S3 / Google Cloud Storage)
------------------------------------------------------
Used for: Raw video files, processed video chunks, thumbnails, subtitles

Storage Structure:
  /raw-videos/{user_id}/{video_id}/original.mp4
  /processed-videos/{video_id}/144p/
  /processed-videos/{video_id}/360p/
  /processed-videos/{video_id}/720p/
  /processed-videos/{video_id}/1080p/
  /thumbnails/{video_id}/thumb_default.jpg
  /thumbnails/{video_id}/thumb_custom.jpg
  /subtitles/{video_id}/en.vtt
  /subtitles/{video_id}/hi.vtt

4.6 Apache Kafka (Message Queue / Event Streaming)
---------------------------------------------------
Used for: Async communication between services

Key Topics:
  video.uploaded        --> triggers transcoding pipeline
  video.processed       --> updates video status, notifies user
  video.published       --> updates search index, sends notifications
  user.activity         --> feeds recommendation engine, analytics
  notification.send     --> notification service consumes this
  payment.completed     --> activates premium features

================================================================================
5. VIDEO UPLOAD PIPELINE
================================================================================

STEP-BY-STEP UPLOAD FLOW:

Step 1: Client Requests Upload URL
  - Client sends POST /api/v1/videos/initiate-upload
  - Server creates a video record with status = "uploading"
  - Server generates a pre-signed S3 URL (valid for 1 hour)
  - Server returns the pre-signed URL and video_id to client

Step 2: Client Uploads Directly to S3
  - Client uploads the raw video file DIRECTLY to S3
  - This bypasses the application server (saves bandwidth & cost)
  - For large files: Multipart Upload is used
    * File is split into 100MB chunks
    * Each chunk is uploaded in parallel
    * S3 assembles the chunks into the final file
  - Client sends progress updates to server every 10 seconds

Step 3: Upload Completion Notification
  - S3 triggers an event notification when upload is complete
  - OR Client sends POST /api/v1/videos/{video_id}/upload-complete
  - Video Service updates status = "processing"
  - Video Service publishes message to Kafka topic: video.uploaded

Step 4: Transcoding Triggered
  - Video Processing Service consumes the Kafka message
  - Picks up the raw video from S3
  - Starts transcoding pipeline (detailed in section 6)

RESUMABLE UPLOADS:
  - If upload fails midway, client can resume from the last chunk
  - Server keeps track of uploaded chunks in Redis
  - Client queries GET /api/v1/videos/{video_id}/upload-status
  - Server returns last successful chunk number
  - Client resumes from that chunk

UPLOAD VALIDATION:
  - Max file size check: 256 GB
  - Allowed formats: MP4, MOV, AVI, MKV, WMV, FLV, WebM
  - Virus/malware scanning before processing
  - Content hash (MD5/SHA256) verification to ensure no corruption

================================================================================
6. VIDEO PROCESSING & TRANSCODING
================================================================================

This is one of the most compute-intensive parts of the system.

WHY TRANSCODING?
  - Users upload videos in many different formats (MP4, AVI, MKV, etc.)
  - We need a single standard format for streaming
  - Different users have different internet speeds → different quality
  - Mobile users need smaller file sizes
  - We need HLS or DASH format for adaptive streaming

TRANSCODING PIPELINE:

Stage 1: Validation & Preprocessing
  - Verify file integrity
  - Extract metadata: duration, frame rate, codec, resolution, bitrate
  - Detect content issues (black frames, silent audio)
  - Run virus scan

Stage 2: Video Segmentation
  - Split video into small segments (usually 2-10 seconds each)
  - Segments are independent and can be transcoded in parallel
  - This is how we achieve fast processing of long videos

Stage 3: Parallel Transcoding (Multiple Workers)
  Each resolution is transcoded on a SEPARATE worker in parallel:

  Resolution     Bitrate       Workers
  144p           100 kbps      1 worker
  240p           300 kbps      1 worker
  360p           500 kbps      1 worker
  480p           1000 kbps     1 worker
  720p           2500 kbps     2 workers
  1080p          5000 kbps     2 workers
  1080p HDR      8000 kbps     2 workers
  4K             25000 kbps    4 workers

  Tool used: FFmpeg (industry standard, open source)

  FFmpeg command example for 720p:
  ffmpeg -i input.mp4 -vf scale=1280:720 -c:v h264 -b:v 2500k
         -c:a aac -b:a 128k -hls_time 6 -hls_playlist_type vod
         output_720p.m3u8

Stage 4: Audio Processing
  - Extract audio track
  - Normalize volume levels
  - Create multiple audio tracks (for different languages if available)
  - Generate audio-only streams for low-bandwidth situations

Stage 5: Thumbnail Generation
  - Auto-generate 3 thumbnails from different points in the video
  - Allow creator to upload custom thumbnail
  - Thumbnail sizes: 1280x720, 640x360, 320x180

Stage 6: Subtitle & Caption Processing
  - Accept uploaded subtitle files (SRT, VTT formats)
  - Auto-generate captions using Speech-to-Text (Google Speech API)
  - Translate captions to other languages using Translation API
  - Burn-in captions option for accessibility

Stage 7: HLS/DASH Manifest Generation
  - Create a master playlist file (M3U8 for HLS)
  - The playlist tells the player which quality levels are available
  - Each quality level has its own segment playlist

  Master Playlist (master.m3u8):
  #EXTM3U
  #EXT-X-STREAM-INF:BANDWIDTH=100000,RESOLUTION=256x144
  144p/playlist.m3u8
  #EXT-X-STREAM-INF:BANDWIDTH=500000,RESOLUTION=640x360
  360p/playlist.m3u8
  #EXT-X-STREAM-INF:BANDWIDTH=2500000,RESOLUTION=1280x720
  720p/playlist.m3u8
  #EXT-X-STREAM-INF:BANDWIDTH=5000000,RESOLUTION=1920x1080
  1080p/playlist.m3u8

Stage 8: Upload to Object Storage
  - All processed segments and playlists uploaded to S3
  - Organized by video_id and quality
  - CDN cache is primed with popular video segments

Stage 9: Update Status
  - Video Processing Service publishes to Kafka: video.processed
  - Video Service updates database: status = "published"
  - Search Service indexes the video
  - Notification Service notifies subscribers

PROCESSING INFRASTRUCTURE:
  - Elastic compute: AWS EC2 with auto-scaling groups
  - GPU instances for faster transcoding
  - Spot/Preemptible instances to save cost (80% cheaper)
  - Job queue with priority: Premium creators get faster processing
  - Monitoring: CloudWatch / Prometheus for job tracking

PROCESSING TIME ESTIMATES:
  - 1 minute of 1080p video → ~2 minutes to fully process all resolutions
  - 1 hour video → ~120 minutes (but parallel, so faster in practice)
  - We publish 720p first (fastest to transcode), then higher resolutions follow

================================================================================
7. CONTENT DELIVERY NETWORK (CDN)
================================================================================

THE PROBLEM WITHOUT CDN:
  - User in Mumbai requests a video stored in a US server
  - Data travels 14,000 km → high latency → buffering
  - All users hit the same origin server → server overloaded

HOW CDN SOLVES IT:
  - CDN has edge servers (Points of Presence / PoPs) in 100+ cities worldwide
  - Video segments are cached on the nearest edge server
  - User in Mumbai gets served from a Mumbai or Singapore CDN node
  - Latency drops from 200ms to 5ms

CDN ARCHITECTURE:

  Client → Nearest CDN Edge Server
              |
              |-- Cache HIT  → Serve video segment immediately
              |
              |-- Cache MISS → Fetch from CDN Regional Cache
                                   |
                                   |-- Cache HIT → Serve & cache at edge
                                   |
                                   |-- Cache MISS → Fetch from Origin (S3)
                                                    → Cache at regional + edge
                                                    → Serve to client

CDN CACHING STRATEGY:

Cache-Control Headers:
  - Video segments: Cache for 30 days (content never changes)
  - Manifest files (M3U8): Cache for 5 minutes (live streams) or 1 hour (VOD)
  - Thumbnails: Cache for 7 days
  - API responses: Cache for 30-60 seconds

Cache Invalidation:
  - When a video is deleted → purge all CDN caches for that video_id
  - Use CDN API to send purge requests to all edge nodes
  - Takes 1-5 minutes to propagate globally

CDN PROVIDERS USED:
  - Primary: Cloudflare or AWS CloudFront
  - Secondary: Akamai or Fastly (failover)
  - Multi-CDN strategy for resilience and performance

ANYCAST ROUTING:
  - CDN uses Anycast DNS: same IP address is announced from multiple locations
  - User's DNS query resolves to the nearest CDN node automatically
  - No need for the client to know which CDN node to use

CDN FOR LIVE STREAMING:
  - CDN acts as a relay: Origin → CDN Edge → Millions of viewers
  - Low-Latency HLS (LL-HLS) for near real-time streaming
  - CDN handles fan-out: 1 stream → 1 million concurrent viewers

================================================================================
8. VIDEO STREAMING (ADAPTIVE BITRATE STREAMING)
================================================================================

WHAT IS ADAPTIVE BITRATE STREAMING (ABR)?
  - Video is divided into small segments (2-6 seconds each)
  - Each segment is available in multiple qualities (144p to 4K)
  - The video player measures the user's download speed in real-time
  - Player automatically switches to a higher or lower quality
  - Result: Smooth playback without buffering

HOW HLS (HTTP Live Streaming) WORKS:
  1. Player downloads the master playlist (master.m3u8)
  2. Master playlist lists all available quality levels
  3. Player selects initial quality based on network speed estimate
  4. Player downloads the quality-specific playlist (e.g., 720p/playlist.m3u8)
  5. That playlist lists individual segment files (.ts or .m4s files)
  6. Player downloads segments one by one, ahead of playback
  7. Buffer is maintained (usually 15-30 seconds ahead)
  8. ABR algorithm monitors bandwidth → switches quality if needed

ABR ALGORITHM (simplified):
  - Measure bandwidth: track download speed of recent segments
  - If bandwidth > 1.5x current bitrate → step up quality
  - If bandwidth < 0.8x current bitrate → step down quality
  - Hysteresis: Don't switch too frequently (causes jarring)
  - Prefer stepping up gradually, stepping down quickly

DASH vs HLS:
  HLS: Developed by Apple. Works natively on iOS/Safari.
  DASH: Open standard. Works on all modern browsers via JavaScript.
  Most platforms support both.

VIDEO PLAYER:
  - Web: Video.js, Shaka Player, hls.js
  - Mobile: ExoPlayer (Android), AVPlayer (iOS)
  - Smart TV: Platform-specific SDKs

PLAYBACK OPTIMIZATION:
  - Preload: Start downloading next segments before current ends
  - Fast Start: First segment at lowest quality for instant playback
  - Seek: When user seeks, player fetches segment at new timestamp
  - Thumbnail previews on seek bar: Pre-generated image sprites

BUFFER MANAGEMENT:
  - Minimum buffer: 5 seconds (below this → buffering spinner)
  - Target buffer: 15 seconds
  - Maximum buffer: 30 seconds (avoid wasting bandwidth)
  - On mobile: Lower buffer size to save data

================================================================================
9. SEARCH & RECOMMENDATION SYSTEM
================================================================================

9.1 SEARCH SYSTEM
-----------------

INDEXING:
  - When a video is published → index it in Elasticsearch
  - Index fields: title, description, tags, channel name, captions
  - Apply text analysis: lowercase, stemming, stop words removed
  - Boost score based on: view count, like ratio, recency

SEARCH QUERY FLOW:
  1. User types in search box
  2. After 300ms of inactivity → autocomplete API called
  3. Elasticsearch returns top 5 suggestions
  4. User submits search → full search API called
  5. Elasticsearch returns ranked results
  6. Results filtered by: language, region, safe search
  7. Results paginated: 20 per page

RANKING FACTORS:
  - Text relevance (TF-IDF / BM25 scoring)
  - View count
  - Like-to-dislike ratio
  - Watch time (average %)
  - Recency (new videos get a boost)
  - Click-through rate (CTR)
  - Channel authority (subscriber count)

SEARCH LOGGING:
  - Every search query logged to Kafka → analytics pipeline
  - Used to improve ranking, detect trends, train recommendation models

9.2 RECOMMENDATION SYSTEM
--------------------------

This is the most complex part of the system (the YouTube algorithm).

TYPES OF RECOMMENDATIONS:
  a) Homepage feed: What to watch next when you open the app
  b) "Up Next" sidebar: Related videos to currently watching
  c) Email recommendations: Weekly digest of content
  d) Push notifications: New videos from subscriptions

DATA COLLECTED FOR RECOMMENDATIONS:
  - Videos watched + completion rate
  - Search queries
  - Likes, dislikes, shares
  - Subscriptions
  - Watch history
  - Time of day patterns
  - Device type
  - Skip patterns (which parts were skipped)
  - Impressions vs clicks (CTR)

RECOMMENDATION PIPELINE:

Step 1: Candidate Generation
  - Reduce the universe from millions of videos to ~1000 candidates
  - Methods:
    a) Collaborative Filtering: Users who watched X also watched Y
    b) Content-based: Videos similar to what you've watched
    c) Subscriptions: New uploads from subscribed channels
    d) Trending: Popular videos in your region

Step 2: Ranking
  - Score each of the 1000 candidates with a deep learning model
  - Features used:
    * User features: age, gender, location, device
    * Video features: topic, length, quality, recency
    * Context features: time of day, what they just watched
    * Interaction features: watch time, CTR, satisfaction signals
  - Output: Ranked list of top 20-50 videos

Step 3: Filtering
  - Remove already-watched videos (unless rewatchable)
  - Remove age-restricted content for minors
  - Remove flagged/inappropriate content
  - Diversify: Don't show 10 videos on the same topic

Step 4: Serving
  - Results cached per user for 5-10 minutes
  - Refreshed when user scrolls past existing recommendations
  - A/B tested constantly (30+ experiments running at any time)

MACHINE LEARNING MODELS:
  - Two-tower neural network for candidate retrieval
  - Deep neural network for ranking
  - Trained on billions of interactions daily
  - Retrained every 24 hours with new data
  - Deployed using TensorFlow Serving or TorchServe

================================================================================
10. AUTHENTICATION & AUTHORIZATION
================================================================================

AUTHENTICATION FLOW:

Registration:
  1. User submits email + password
  2. Password hashed with bcrypt (cost factor 12)
  3. User record created in PostgreSQL
  4. Verification email sent
  5. Account active after email verified

Login:
  1. User submits credentials
  2. Server verifies password hash
  3. Server generates JWT Access Token (expires in 15 minutes)
  4. Server generates Refresh Token (expires in 30 days)
  5. Refresh Token stored in Redis (can be revoked)
  6. Tokens sent to client

JWT ACCESS TOKEN STRUCTURE:
  Header: { alg: "RS256", typ: "JWT" }
  Payload: {
    user_id: "uuid",
    email: "user@example.com",
    role: "user",
    subscription: "premium",
    iat: 1234567890,
    exp: 1234568790
  }
  Signature: [signed with RSA private key]

TOKEN REFRESH FLOW:
  1. Client sends expired Access Token + Refresh Token
  2. Server verifies Refresh Token against Redis
  3. If valid → Issue new Access Token
  4. If Refresh Token also expired → Force re-login

OAUTH 2.0 (Google/Facebook Login):
  1. User clicks "Login with Google"
  2. Redirect to Google OAuth page
  3. User grants permission
  4. Google returns authorization code
  5. Our server exchanges code for Google access token
  6. Server fetches user info from Google
  7. Create or find local user account
  8. Issue our own JWT tokens

AUTHORIZATION (Role-Based Access Control):
  Roles:
    - viewer: Watch public videos
    - creator: Upload, manage own videos, view analytics
    - moderator: Review flagged content, remove videos
    - admin: Full system access

  Permissions checked at API Gateway level before hitting microservices.

MULTI-FACTOR AUTHENTICATION (MFA):
  - Optional TOTP-based MFA (Google Authenticator)
  - Required for creator accounts with monetization
  - Recovery codes generated during setup

================================================================================
11. NOTIFICATION SYSTEM
================================================================================

TYPES OF NOTIFICATIONS:
  - New video from subscribed channel
  - Someone liked/commented on your video
  - Reply to your comment
  - Live stream starting
  - Milestone reached (1000 subscribers!)
  - Copyright claim on your video
  - Payment processed

NOTIFICATION CHANNELS:
  - Push notifications (mobile apps via FCM/APNs)
  - Email notifications (SendGrid/SES)
  - In-app notifications (bell icon)
  - SMS for critical alerts

NOTIFICATION PIPELINE:
  1. Event occurs (e.g., video uploaded)
  2. Video Service publishes to Kafka: video.published
  3. Notification Service consumes Kafka message
  4. Notification Service:
     a) Fetches subscriber list from User Service
     b) Checks notification preferences per subscriber
     c) Batches notifications (don't send 10M individual requests)
     d) Publishes to notification delivery workers
  5. Delivery workers send push/email/in-app notifications
  6. Delivery status tracked and retried on failure

FANOUT STRATEGY:
  Challenge: A channel with 50 million subscribers uploads a video.
  Sending 50M notifications instantly would overwhelm the system.

  Solution:
  - Use a fanout worker pool
  - Process subscribers in batches of 1000
  - Spread over 30-60 minutes using delayed queues
  - Priority queue: Mobile push first, email second
  - Rate limit per notification channel (e.g., 10K SMS/minute)

NOTIFICATION PREFERENCES:
  - User can control: all notifications, only subscriptions, none
  - Per-channel control: Enable/disable for specific channels
  - Quiet hours: No notifications between 11 PM - 8 AM
  - Stored in Redis for fast access during notification routing

================================================================================
12. ANALYTICS & MONITORING
================================================================================

12.1 CREATOR ANALYTICS
-----------------------
Data creators see:
  - Total views, watch time, revenue
  - Views per video with breakdown by date
  - Audience demographics (age, gender, location)
  - Traffic sources (search, recommended, direct)
  - Audience retention curve per video
  - Revenue per thousand views (RPM)
  - Real-time view counter (updates every 60 seconds)

DATA PIPELINE:
  User events (views, clicks, watch time)
  → Kafka (event streaming)
  → Apache Flink (real-time stream processing)
  → Results stored in Cassandra (time-series)
  → Creator dashboard queries Cassandra

  For historical/batch analytics:
  → Apache Spark (batch processing)
  → Data warehouse (BigQuery / Redshift)
  → BI tools (Looker, Tableau)

12.2 SYSTEM MONITORING
-----------------------
Infrastructure Monitoring:
  - Prometheus: Collect metrics from all services
  - Grafana: Visualize dashboards
  - AlertManager: Send alerts when thresholds breached

Key Metrics Tracked:
  - API latency (p50, p95, p99)
  - Error rates per service
  - CPU, Memory, Disk usage per server
  - Kafka consumer lag
  - Cache hit/miss ratio
  - Active concurrent streams
  - Buffering ratio per CDN region
  - Transcoding job queue depth

Logging:
  - ELK Stack (Elasticsearch, Logstash, Kibana)
  - Structured JSON logs from all services
  - Log retention: 30 days hot, 1 year cold (S3)

Distributed Tracing:
  - Jaeger or Zipkin
  - Every request gets a unique Trace ID
  - Trace flows through all microservices
  - Helps debug slow requests across services

ALERTING RULES:
  - Error rate > 1% → PagerDuty alert to on-call engineer
  - API latency p99 > 500ms → Warning alert
  - Disk usage > 80% → Scale storage
  - Kafka consumer lag > 100K messages → Scale consumers

================================================================================
13. SCALABILITY & LOAD BALANCING
================================================================================

13.1 HORIZONTAL SCALING
-------------------------
Every service is stateless and can run multiple instances.

Stateless Design:
  - No session stored on server (use Redis/JWT)
  - Any instance can handle any request
  - Add more instances to handle more load
  - Remove instances during low traffic (auto-scaling)

Auto-Scaling Policy:
  - Scale OUT when: CPU > 70% for 3 minutes
  - Scale IN when: CPU < 30% for 10 minutes
  - Minimum instances: 3 (for high availability)
  - Maximum instances: 1000 (cost cap)

13.2 LOAD BALANCING
--------------------
Layer 4 (TCP/IP level): AWS NLB, HAProxy
  - Fastest, simple round-robin or least connections
  - Used for database connections

Layer 7 (HTTP level): AWS ALB, NGINX
  - Routes based on URL path, headers
  - /api/videos/* → Video Service cluster
  - /api/users/* → User Service cluster
  - Sticky sessions support (if needed)
  - Health checks: Removes unhealthy instances

Load Balancing Algorithms:
  - Round Robin: Distribute evenly in order
  - Least Connections: Send to server with fewest active connections
  - IP Hash: Same client always goes to same server (session affinity)
  - Weighted: Send more to powerful servers

13.3 DATABASE SCALING
---------------------
Read Replicas:
  - Primary DB handles writes
  - 3-5 Read Replicas handle reads
  - 99% of operations are reads
  - Replication lag typically < 100ms

Sharding:
  - Horizontal partitioning of data
  - Shard key: user_id
  - Consistent hashing for shard assignment
  - Each shard is a separate PostgreSQL cluster

Connection Pooling:
  - PgBouncer in front of PostgreSQL
  - Limits actual DB connections
  - Allows thousands of app connections using few DB connections

13.4 GEOGRAPHIC DISTRIBUTION (MULTI-REGION)
--------------------------------------------
Deploy in multiple AWS/GCP regions:
  - US East (primary)
  - US West
  - Europe (Frankfurt)
  - Asia Pacific (Singapore, Tokyo)
  - India (Mumbai)

Data Replication Strategy:
  - User metadata: Eventually consistent replication across regions
  - Videos: Stored in S3 with cross-region replication
  - Active data: Served from nearest region
  - Writes: Go to nearest region, replicated async

Global Load Balancing:
  - AWS Route 53 with latency-based routing
  - User request routes to nearest healthy region
  - If a region is down → DNS failover to next nearest region

================================================================================
14. CACHING STRATEGY
================================================================================

CACHE LAYERS (Multiple levels):

Level 1: Client-side Cache (Browser / App)
  - Browser caches static assets (JS, CSS, images)
  - Video segments cached locally after first view
  - Metadata cached for 30 seconds

Level 2: CDN Cache (Edge Servers)
  - Video segments: Cached indefinitely (content-addressed)
  - Thumbnails: Cached for 7 days
  - API responses: Cached for 30-60 seconds

Level 3: API Gateway Cache
  - Common API responses cached at gateway
  - Popular video metadata: 60 seconds
  - Trending list: 5 minutes

Level 4: Application Cache (Redis)
  - User sessions: Until logout
  - Video metadata: 5 minutes
  - Trending videos: 1 minute
  - Search results: 30 seconds
  - Subscription lists: 1 minute

Level 5: Database Cache
  - PostgreSQL has internal buffer cache
  - Frequently accessed rows stay in memory
  - Configure shared_buffers = 25% of RAM

CACHE INVALIDATION STRATEGIES:

TTL (Time to Live):
  - Set expiry time on all cached data
  - Data automatically expires after TTL
  - Simple but may serve stale data briefly

Write-Through:
  - Write to cache AND database simultaneously
  - Ensures cache is always fresh
  - Slightly slower writes

Write-Behind (Write-Back):
  - Write to cache immediately
  - Async write to database later
  - Faster writes, risk of data loss
  - Used for view counters

Cache-Aside (Lazy Loading):
  - App checks cache first
  - If miss → fetch from DB → store in cache → return
  - Most common pattern

HOT KEY PROBLEM:
  Problem: A viral video gets 10M requests in 1 minute.
  All requests hit the same Redis cache key.

  Solution:
  - Replicate hot keys across multiple Redis nodes
  - Add a random suffix: video:meta:123:1, video:meta:123:2
  - Route requests to random replica
  - Eliminates single hot key bottleneck

================================================================================
15. SECURITY
================================================================================

15.1 DIGITAL RIGHTS MANAGEMENT (DRM)
--------------------------------------
For protecting premium content (Netflix-style):

DRM Systems:
  - Widevine (Google) → Chrome, Android, Smart TVs
  - FairPlay (Apple) → Safari, iOS
  - PlayReady (Microsoft) → Edge, Windows

How DRM Works:
  1. Video is encrypted before storage (AES-128 or AES-256)
  2. Encryption keys managed by Key Management Service (KMS)
  3. Player requests license from License Server
  4. License Server verifies user has access rights
  5. License Server sends decryption key (valid for session duration)
  6. Player decrypts and plays video in secure memory
  7. No way to save the decrypted stream

15.2 CONTENT SECURITY
----------------------
HLS Encryption (for free content protection):
  - Video segments encrypted with AES-128
  - Encryption key delivered via secure URL
  - Key URL requires authentication token
  - Prevents casual download and sharing

Signed URLs:
  - Every video segment URL is signed with a secret key
  - URL contains: path + expiry time + user_id + HMAC signature
  - CDN validates signature before serving
  - URLs expire after 8 hours (prevents sharing)

Hotlink Protection:
  - CDN blocks requests from unauthorized referrer domains
  - Only requests from official apps are allowed

15.3 API SECURITY
-----------------
HTTPS Everywhere:
  - TLS 1.3 for all connections
  - HTTP Strict Transport Security (HSTS)
  - Certificate rotation every 90 days

Input Validation:
  - Sanitize all user inputs
  - Parameterized queries to prevent SQL injection
  - Limit request body size to prevent DoS

Rate Limiting:
  - Per IP: 100 requests/minute for anonymous
  - Per user: 1000 requests/minute
  - Login attempts: 5 per minute per IP (brute force protection)
  - CAPTCHA after repeated failures

DDoS Protection:
  - Cloudflare DDoS mitigation (handles volumetric attacks)
  - Rate limiting at CDN edge
  - WAF (Web Application Firewall) rules
  - BGP blackholing for extreme DDoS

15.4 DATA PRIVACY
-----------------
- GDPR compliance for EU users
- CCPA compliance for California users
- Data minimization: Collect only what's needed
- Right to deletion: Delete user data on request within 30 days
- Data encryption at rest (AES-256) and in transit (TLS 1.3)
- PII (Personal Identifiable Information) anonymized in analytics

15.5 CONTENT MODERATION
------------------------
- Automated: ML models detect policy violations (nudity, violence, hate speech)
- Manual: Human reviewers for flagged content
- User reporting system: Report button on every video
- Copyright detection: Content ID system compares video fingerprints
- Age verification for restricted content
- CSAM (Child Safety) detection using PhotoDNA

================================================================================
16. FAULT TOLERANCE & DISASTER RECOVERY
================================================================================

FAILURE SCENARIOS AND SOLUTIONS:

Scenario 1: Single Server Failure
  - Multiple instances running (minimum 3 per service)
  - Load balancer detects failure via health checks
  - Traffic rerouted to healthy instances within 30 seconds
  - Auto-scaling launches replacement instance

Scenario 2: Database Primary Failure
  - Read replicas configured for automatic failover
  - Standby replica promoted to primary within 60 seconds
  - RDS Multi-AZ or Patroni for automatic failover
  - Data loss: < 5 seconds (replication lag)

Scenario 3: Cache Failure (Redis Down)
  - Circuit breaker activates
  - Requests go directly to database
  - Increased DB load but system keeps working
  - Redis Sentinel or Redis Cluster for HA

Scenario 4: CDN Edge Node Failure
  - Multi-CDN setup: Cloudflare + Akamai
  - DNS failover to backup CDN within seconds
  - Client retries automatically

Scenario 5: Entire Data Center / Region Failure
  - Active-Active multi-region setup
  - DNS failover routes traffic to another region
  - Recovery Time Objective (RTO): < 5 minutes
  - Recovery Point Objective (RPO): < 30 seconds

CIRCUIT BREAKER PATTERN:
  - If Service A calls Service B and B keeps failing
  - After 5 failures → Circuit breaker OPENS
  - All calls to B short-circuit and return an error immediately
  - After 30 seconds → Circuit tries again (HALF-OPEN)
  - If B is healthy → Circuit CLOSES (normal operation)
  - Prevents cascading failures across services

CHAOS ENGINEERING:
  - Netflix's "Chaos Monkey" approach
  - Intentionally kill random services in production
  - Ensures the system is truly resilient
  - Run chaos experiments weekly
  - Identify single points of failure before users do

BACKUP STRATEGY:
  - Database: Full daily backup, incremental every hour
  - Videos: Stored in S3 with 11 nines (99.999999999%) durability
  - Cross-region replication of all S3 buckets
  - Backup testing: Restore drills every quarter

================================================================================
17. COST OPTIMIZATION
================================================================================

BIGGEST COST DRIVERS:
  1. Storage (videos take massive space)
  2. CDN bandwidth (serving billions of views)
  3. Compute (transcoding is CPU-intensive)
  4. Egress (data transfer out of cloud)

OPTIMIZATION STRATEGIES:

Storage:
  - S3 Intelligent Tiering: Auto-move cold videos to cheaper storage
    * Hot (< 30 days old): S3 Standard
    * Warm (30-90 days): S3 Standard-IA
    * Cold (> 90 days): S3 Glacier
  - Delete lower resolutions of unpopular videos (< 100 views in 1 year)
  - Deduplication: Detect and merge identical uploads
  - Compression: Use modern codecs (H.265/HEVC, AV1) = 50% smaller files

Compute (Transcoding):
  - Use Spot/Preemptible instances: 70-90% cheaper than on-demand
  - Non-urgent jobs (unpopular channels) use Spot instances
  - Priority jobs (top creators) use reserved instances
  - Schedule batch transcoding during off-peak hours

CDN:
  - Negotiate volume discounts with CDN providers
  - Use multi-CDN: Choose cheapest provider per region
  - Cache aggressively to reduce origin fetches
  - Adaptive bitrate reduces bandwidth (users on slow connections get smaller files)

Video Not Served from CDN:
  - Very old, rarely watched videos: Serve from S3 directly
  - Pre-warm CDN cache for trending/viral videos before traffic hits

Cost per User (YouTube estimate):
  - Storage: ~$0.10/user/month
  - CDN: ~$0.50/user/month
  - Compute: ~$0.20/user/month
  - Total infrastructure: ~$1-2/user/month
  - Revenue per user (ads): ~$3-8/user/month → Profit!

================================================================================
18. ADVANCED TOPICS
================================================================================

18.1 LIVE STREAMING ARCHITECTURE
----------------------------------
For features like YouTube Live / Twitch:

Ingest:
  - Creator uses OBS, Streamlabs, or camera app
  - Streams via RTMP protocol to our Ingest servers
  - Ingest server: Nginx-RTMP module or Wowza
  - Multiple ingest points globally (pick nearest server)

Processing:
  - Ingest server transcodes live stream to HLS in real-time
  - Create multiple quality variants simultaneously
  - Target latency: 5-30 seconds (standard), 2-5 seconds (low-latency)

Delivery:
  - CDN distributes live HLS chunks to viewers
  - Viewer count scales independently of creator's bandwidth
  - DVR feature: Buffer last 4 hours of stream for rewind

Chat:
  - WebSocket connections for real-time chat
  - Apache Kafka for chat message fanout
  - Chat messages stored in Cassandra
  - Auto-moderation with ML models

18.2 VIDEO DEDUPLICATION
-------------------------
Problem: Users upload the same copyrighted video repeatedly.

Solution: Video Fingerprinting
  - Generate perceptual hash of video content (pHash)
  - Compare hash against database of known videos
  - Even if video is re-encoded or slightly edited, hash matches
  - If match found → block upload or claim copyright

Tools:
  - Content ID (YouTube's proprietary system)
  - Open-source alternatives: dejavu, chromaprint

18.3 OFFLINE VIEWING (Netflix Downloads)
-----------------------------------------
  - User taps "Download" in the app
  - Video downloaded in encrypted format to device storage
  - License issued with expiry (e.g., 30 days, or until subscription active)
  - License enforced by DRM system
  - Content unusable if subscription expires

18.4 COMMENT SYSTEM AT SCALE
-----------------------------
  - Comments stored in Cassandra (partitioned by video_id)
  - Top-level comments paginated (load 20 at a time)
  - Replies are nested (threaded)
  - Like counts on comments updated via Redis + batch flush
  - Spam detection: ML classifier on comment text
  - Toxic content: Perspective API by Google

18.5 A/B TESTING INFRASTRUCTURE
--------------------------------
  - Split users into groups (e.g., 50%/50%)
  - Each group sees a different version of a feature
  - Metrics collected: CTR, watch time, churn rate
  - Statistical significance calculated automatically
  - Winner deployed to 100% users
  - 30+ A/B tests running simultaneously at YouTube

18.6 CONTENT ID / COPYRIGHT SYSTEM
------------------------------------
  - Content owners upload reference files
  - System generates audio + video fingerprints
  - Every uploaded video scanned against fingerprint database
  - If match: Options → Block, Monetize (ads go to rights holder), Track
  - DMCA takedown request flow automated

================================================================================
19. CAPACITY ESTIMATION
================================================================================

STORAGE ESTIMATION:
  - 500 hours of video uploaded per minute
  - 1 hour of raw video ≈ 1.5 GB (1080p)
  - 500 hours × 1.5 GB = 750 GB raw per minute
  - After transcoding all resolutions: ~3x multiplier = 2.25 TB/minute
  - Per day: 2.25 TB × 60 × 24 ≈ 3.24 PB/day
  - Existing storage (YouTube) estimated at 1+ Exabyte (1,000 PB)

BANDWIDTH ESTIMATION:
  - 1 billion hours watched per day
  - Average bitrate watched: 1 Mbps (mix of all qualities)
  - Total bandwidth: 1B hours × 3600 seconds × 1 Mbps = 3.6 × 10^18 bits
  - Per second: 3.6 × 10^18 / 86400 ≈ 41.6 Tbps average
  - Peak (2x average): ~83 Tbps
  - This is served through global CDN networks

SERVER ESTIMATION:
  - Each streaming server handles ~10,000 concurrent streams
  - 50M peak concurrent users → 5,000 streaming servers
  - Transcoding: 500 hours/min → need ~10,000 transcoding workers
  - API servers: ~2,000 servers (with load balancing)
  - Database: ~100 DB servers (primaries + replicas + shards)

COST ESTIMATION (Monthly, rough):
  - Storage (3.24 PB/day × 30 days = ~100 PB): ~$2M
  - CDN bandwidth (41 Tbps average × 30 days): ~$15M
  - Compute (transcoding + API servers): ~$5M
  - Databases: ~$2M
  - Networking, monitoring, misc: ~$3M
  Total: ~$27M/month

================================================================================
20. SUMMARY & ARCHITECTURE DIAGRAM (TEXT FORMAT)
================================================================================

COMPLETE SYSTEM FLOW - VIDEO UPLOAD:

[Creator] → [Mobile/Web App]
  → [API Gateway] (auth, rate limit)
  → [Video Service] (create record, generate pre-signed URL)
  → [Client uploads directly to S3]
  → [S3 triggers event] → [Kafka: video.uploaded]
  → [Transcoding Workers] (FFmpeg, parallel processing)
  → [Multiple resolutions created] → [Stored in S3]
  → [HLS manifest generated]
  → [Kafka: video.processed]
  → [Video Service] (status = published)
  → [Elasticsearch] (video indexed)
  → [Notification Service] (notify subscribers)
  → [CDN pre-warmed with segments]

COMPLETE SYSTEM FLOW - VIDEO WATCH:

[Viewer] → [Mobile/Web App]
  → [API Gateway]
  → [Video Service] (fetch metadata from cache/DB)
  → [Return video metadata + master playlist URL]
  → [Player requests master.m3u8 from CDN]
  → [CDN serves playlist] (cache hit or fetch from S3)
  → [Player selects quality based on bandwidth]
  → [Player requests video segments from CDN]
  → [CDN serves segments] (edge cache → regional cache → S3)
  → [Video plays smoothly]
  → [View event] → [Kafka] → [Redis counter++] → [DB updated batch]
  → [Analytics pipeline] → [Creator dashboard updated]

HIGH-LEVEL ARCHITECTURE TEXT DIAGRAM:

    ┌─────────────────────────────────────────┐
    │              CLIENTS                    │
    │   Web  |  iOS  |  Android  |  Smart TV  │
    └─────────────────┬───────────────────────┘
                      │ HTTPS
    ┌─────────────────▼───────────────────────┐
    │         GLOBAL LOAD BALANCER            │
    │      (Route53, Anycast DNS)             │
    └─────────────────┬───────────────────────┘
                      │
    ┌─────────────────▼───────────────────────┐
    │              CDN LAYER                  │
    │   (Cloudflare / Akamai / CloudFront)    │
    │     100+ Edge PoPs Worldwide            │
    └──────┬──────────────────────┬───────────┘
    Static │                      │ API
    Assets │               ┌──────▼──────────┐
           │               │   API GATEWAY   │
           │               │  (Kong/NGINX)   │
           │               └──────┬──────────┘
           │                      │
           │     ┌────────────────▼────────────────────────┐
           │     │           MICROSERVICES                 │
           │     │                                         │
           │     │  [User]  [Video]  [Search]  [Notify]   │
           │     │  [Upload][Recommend][Analytics][Live]   │
           │     └────────┬──────────────────┬────────────┘
           │              │                  │
    ┌──────▼──────┐  ┌────▼──────┐  ┌───────▼──────┐
    │   Object   │  │  Message  │  │  Data Layer  │
    │  Storage   │  │   Queue   │  │              │
    │    (S3)    │  │  (Kafka)  │  │ PostgreSQL   │
    │   Videos   │  │           │  │ Cassandra    │
    │  Segments  │  │           │  │ Redis        │
    │ Thumbnails │  │           │  │ Elasticsearch│
    └────────────┘  └───────────┘  └──────────────┘

KEY TECHNOLOGY STACK SUMMARY:
------------------------------
Frontend:         React (Web), React Native (Mobile)
API Gateway:      Kong / NGINX
Backend:          Go / Java / Python (microservices)
Message Queue:    Apache Kafka
Cache:            Redis Cluster
Relational DB:    PostgreSQL (sharded)
NoSQL DB:         Apache Cassandra
Search:           Elasticsearch
Object Storage:   Amazon S3 / Google Cloud Storage
CDN:              Cloudflare + AWS CloudFront
Video Processing: FFmpeg on EC2 GPU instances
Container:        Docker + Kubernetes (EKS)
Monitoring:       Prometheus + Grafana + PagerDuty
Logging:          ELK Stack (Elasticsearch, Logstash, Kibana)
Tracing:          Jaeger / Zipkin
CI/CD:            GitHub Actions + ArgoCD
ML/Recommendations: TensorFlow / PyTorch + Kubeflow
Streaming:        Apache Flink (real-time), Apache Spark (batch)

================================================================================
CONCLUSION
================================================================================

Building a video streaming platform at the scale of YouTube or Netflix requires:

1. Thinking about SCALE from day one
2. Choosing the RIGHT database for each use case
3. Making the system ASYNCHRONOUS wherever possible (Kafka)
4. CACHING aggressively at every layer
5. Using CDN to push content close to users
6. Making every service STATELESS for horizontal scaling
7. Planning for FAILURES (circuit breakers, replicas, multi-region)
8. MONITORING everything and alerting proactively
9. OPTIMIZING costs without sacrificing performance
10. SECURITY as a first-class citizen, not an afterthought

The system described above can handle:
  - 500+ hours of video uploaded per minute
  - 1 billion hours of video watched per day
  - 50 million concurrent viewers
  - 99.99% uptime
  - Sub-second video start time for most users globally

This design represents years of engineering evolution. Real platforms like
YouTube and Netflix have hundreds of engineers working on individual
components described in this document.

================================================================================
END OF DOCUMENT
Author: System Design Guide
Topic: Video Streaming Platform (YouTube/Netflix Style)
Level: Basic to Advanced
================================================================================