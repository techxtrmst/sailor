# Design Document: Search Infrastructure

## Overview

This document describes the technical design for a self-hosted search infrastructure that serves as a cost-effective, Serper-compatible alternative. The system is built in Go for high concurrency, using a microservices architecture with clear separation of concerns. The design prioritizes fault tolerance, graceful degradation, and operational simplicity.

### Technology Stack Decisions

Based on research and the requirements for high concurrency, low latency, and reliability:

| Component          | Technology           | Rationale                                                                                       |
| ------------------ | -------------------- | ----------------------------------------------------------------------------------------------- |
| API Gateway        | Go Fiber             | Fastest Go web framework (built on fasthttp), Express-like API, excellent middleware support    |
| Job Queue          | Redis Streams        | Native Go support, persistence, consumer groups, simpler ops than Kafka/RabbitMQ for this scale |
| HTTP Client        | azuretls-client      | TLS fingerprint spoofing (JA3/JA4), HTTP/2 support, browser mimicry                             |
| HTML Parser        | goquery              | jQuery-like syntax, mature, excellent for SERP parsing                                          |
| Headless Browser   | chromedp             | Pure Go, direct CDP communication, no external drivers needed                                   |
| CAPTCHA Solving    | 2Captcha/CapSolver   | Industry standard, supports reCAPTCHA/hCaptcha                                                  |
| Cache L1           | go-cache (in-memory) | Simple, fast, TTL support                                                                       |
| Cache L2           | Redis                | Persistence, clustering, pub/sub for invalidation                                               |
| Metrics            | Prometheus + Grafana | Industry standard, excellent Go client                                                          |
| Structured Logging | zerolog              | Zero-allocation JSON logging                                                                    |

## Architecture

```
┌────────────────────────────────────────────────────────────────────────────────┐
│                                   Clients                                      │
└─────────────────────────────────────┬──────────────────────────────────────────┘
                                      │
                                      ▼
┌────────────────────────────────────────────────────────────────────────────────┐
│                              API Gateway (Fiber)                               │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────────────┐  │
│  │ Auth MW  │ │ Rate Lim │ │ Cache MW │ │ Validate │ │ Request Router       │  │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────────────────┘  │
└─────────────────────────────────────┬──────────────────────────────────────────┘
                                      │
                    ┌─────────────────┼─────────────────┐
                    │                 │                 │
                    ▼                 ▼                 ▼
            ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
            │   L1 Cache   │  │   L2 Cache   │  │  Job Broker  │
            │  (go-cache)  │  │   (Redis)    │  │(Redis Stream)│
            └──────────────┘  └──────────────┘  └──────┬───────┘
                                                       │
                                                       ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           Worker Scheduler                                      │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────────────┐    │
│  │ Job Puller   │ │ Retry Logic  │ │ Cooldown Mgr │ │ Provider Selector    │    │
│  └──────────────┘ └──────────────┘ └──────────────┘ └──────────────────────┘    │
└─────────────────────────────────────┬───────────────────────────────────────────┘
                                      │
                    ┌─────────────────┼─────────────────┐
                    │                 │                 │
                    ▼                 ▼                 ▼
            ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
            │ Scraper Pool │  │Browser Svc   │  │Serper Fallbk │
            │(azuretls-cli)│  │  (chromedp)  │  │   (HTTP)     │
            └──────┬───────┘  └──────┬───────┘  └──────────────┘
                   │                 │
                   ▼                 ▼
            ┌──────────────┐  ┌──────────────┐
            │ Proxy Pool   │  │CAPTCHA Solver│
            │(Multi-Provdr)│  │(2Cap/CapSolv)│
            └──────────────┘  └──────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           Parser Service                                        │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────────────┐    │
│  │Google Parser │ │ Bing Parser  │ │ Brave Parser │ │ DuckDuckGo Parser    │    │
│  └──────────────┘ └──────────────┘ └──────────────┘ └──────────────────────┘    │
│                              │                                                  │
│                              ▼                                                  │
│                    ┌──────────────────┐                                         │
│                    │ JSON Normalizer  │                                         │
│                    │ (Serper Schema)  │                                         │
│                    └──────────────────┘                                         │
└─────────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                        Observability & Admin                                    │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────────────┐    │
│  │  Prometheus  │ │   Grafana    │ │   Zerolog    │ │   Admin API          │    │
│  └──────────────┘ └──────────────┘ └──────────────┘ └──────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## Components and Interfaces

### 1. API Gateway Service

The API Gateway is the entry point for all client requests, built with Go Fiber for maximum performance.

```go
// SearchRequest represents the incoming search request (Serper-compatible)
type SearchRequest struct {
    Q           string `json:"q" validate:"required,min=1,max=2048"`
    GL          string `json:"gl,omitempty"`           // Country code (e.g., "us")
    HL          string `json:"hl,omitempty"`           // Language code (e.g., "en")
    Num         int    `json:"num,omitempty"`          // Number of results (1-100)
    Autocorrect bool   `json:"autocorrect,omitempty"`
    Type        string `json:"type,omitempty"`         // web, images, news, etc.
    Provider    string `json:"provider,omitempty"`     // google, bing, brave, duckduckgo
    Async       bool   `json:"async,omitempty"`        // Return job ID for polling
}

// SearchResponse represents the Serper-compatible response
type SearchResponse struct {
    SearchParameters SearchParameters `json:"searchParameters"`
    Organic          []OrganicResult  `json:"organic"`
    KnowledgeGraph   *KnowledgeGraph  `json:"knowledgeGraph,omitempty"`
    PeopleAlsoAsk    []PeopleAlsoAsk  `json:"peopleAlsoAsk,omitempty"`
    RelatedSearches  []RelatedSearch  `json:"relatedSearches,omitempty"`
}

// APIGateway defines the gateway interface
type APIGateway interface {
    // HandleSearch processes search requests
    HandleSearch(ctx *fiber.Ctx) error
    // HandleAsyncResult retrieves async job results
    HandleAsyncResult(ctx *fiber.Ctx) error
    // ValidateAPIKey validates the API key from header
    ValidateAPIKey(key string) (*APIKeyInfo, error)
    // CheckRateLimit checks if request is within rate limits
    CheckRateLimit(keyID string) (bool, error)
}
```

### 2. Job Broker Service

The Job Broker manages job queuing using Redis Streams for persistence and consumer groups.

```go
// Job represents a search job in the queue
type Job struct {
    ID          string        `json:"id"`
    Request     SearchRequest `json:"request"`
    APIKeyID    string        `json:"api_key_id"`
    Priority    int           `json:"priority"`
    Attempts    int           `json:"attempts"`
    MaxAttempts int           `json:"max_attempts"`
    State       JobState      `json:"state"`
    CreatedAt   time.Time     `json:"created_at"`
    UpdatedAt   time.Time     `json:"updated_at"`
    Error       string        `json:"error,omitempty"`
}

type JobState string

const (
    JobStatePending    JobState = "pending"
    JobStateProcessing JobState = "processing"
    JobStateCompleted  JobState = "completed"
    JobStateFailed     JobState = "failed"
)

// JobBroker defines the job queue interface
type JobBroker interface {
    // Enqueue adds a job to the queue with priority
    Enqueue(ctx context.Context, job *Job) error
    // Dequeue retrieves the next job for processing
    Dequeue(ctx context.Context, consumerID string) (*Job, error)
    // Acknowledge marks a job as successfully processed
    Acknowledge(ctx context.Context, jobID string) error
    // Fail marks a job as failed and schedules retry if applicable
    Fail(ctx context.Context, jobID string, err error) error
    // GetJob retrieves job status by ID
    GetJob(ctx context.Context, jobID string) (*Job, error)
    // GetQueueDepth returns current queue depth
    GetQueueDepth(ctx context.Context) (int64, error)
}
```

### 3. Worker Scheduler Service

The Worker Scheduler coordinates job execution with intelligent retry and provider selection.

```go
// WorkerConfig holds worker configuration
type WorkerConfig struct {
    MaxConcurrency    int           `yaml:"max_concurrency"`
    RetryBaseDelay    time.Duration `yaml:"retry_base_delay"`
    RetryMaxDelay     time.Duration `yaml:"retry_max_delay"`
    RetryJitterFactor float64       `yaml:"retry_jitter_factor"`
    JobTimeout        time.Duration `yaml:"job_timeout"`
}

// ProviderCooldown tracks cooldown state per provider
type ProviderCooldown struct {
    Provider  string
    CoolUntil time.Time
    Reason    string
}

// WorkerScheduler defines the worker interface
type WorkerScheduler interface {
    // Start begins processing jobs
    Start(ctx context.Context) error
    // Stop gracefully stops the worker
    Stop(ctx context.Context) error
    // ProcessJob handles a single job with retries
    ProcessJob(ctx context.Context, job *Job) (*SearchResponse, error)
    // GetProviderCooldowns returns current cooldown states
    GetProviderCooldowns() []ProviderCooldown
    // SetProviderCooldown manually sets a provider cooldown
    SetProviderCooldown(provider string, duration time.Duration, reason string)
}
```

### 4. Scraper Pool Service

The Scraper Pool manages HTTP fetching with proxy rotation and TLS fingerprinting.

```go
// Proxy represents a proxy server
type Proxy struct {
    ID          string            `json:"id"`
    Provider    string            `json:"provider"`
    URL         string            `json:"url"`
    Type        ProxyType         `json:"type"` // residential, datacenter
    Country     string            `json:"country"`
    Health      ProxyHealth       `json:"health"`
    LastUsed    time.Time         `json:"last_used"`
    SuccessRate float64           `json:"success_rate"`
    AvgLatency  time.Duration     `json:"avg_latency"`
    CoolUntil   time.Time         `json:"cool_until"`
    Metadata    map[string]string `json:"metadata"`
}

type ProxyType string
type ProxyHealth string

const (
    ProxyTypeResidential ProxyType = "residential"
    ProxyTypeDatacenter  ProxyType = "datacenter"
    
    ProxyHealthHealthy   ProxyHealth = "healthy"
    ProxyHealthDegraded  ProxyHealth = "degraded"
    ProxyHealthUnhealthy ProxyHealth = "unhealthy"
)

// FetchRequest represents a scraping request
type FetchRequest struct {
    URL             string
    Provider        string // google, bing, etc.
    TargetCountry   string
    Headers         map[string]string
    TLSFingerprint  string // JA3 hash to mimic
    Timeout         time.Duration
}

// FetchResponse represents the scraping result
type FetchResponse struct {
    StatusCode int
    Body       []byte
    Headers    map[string]string
    ProxyUsed  string
    Latency    time.Duration
    Blocked    bool
    BlockType  string // captcha, 403, 429, etc.
}

// ScraperPool defines the scraper interface
type ScraperPool interface {
    // Fetch performs an HTTP request through a proxy
    Fetch(ctx context.Context, req *FetchRequest) (*FetchResponse, error)
    // SelectProxy chooses the best proxy for the request
    SelectProxy(provider string, country string) (*Proxy, error)
    // MarkProxyHealth updates proxy health status
    MarkProxyHealth(proxyID string, health ProxyHealth, reason string)
    // AddProxy adds a new proxy to the pool
    AddProxy(proxy *Proxy) error
    // RemoveProxy removes a proxy from the pool
    RemoveProxy(proxyID string) error
    // GetProxyStats returns pool statistics
    GetProxyStats() *ProxyPoolStats
}

// ProxyProvider defines the interface for proxy providers
type ProxyProvider interface {
    // Name returns the provider name
    Name() string
    // GetProxies fetches available proxies from the provider
    GetProxies(ctx context.Context) ([]*Proxy, error)
    // RefreshProxy refreshes a specific proxy (if supported)
    RefreshProxy(ctx context.Context, proxyID string) (*Proxy, error)
    // ValidateCredentials checks if provider credentials are valid
    ValidateCredentials(ctx context.Context) error
}
```

### 5. Browser Fallback Service

The Browser Service handles JavaScript rendering and CAPTCHA solving using chromedp.

```go
// BrowserRequest represents a browser rendering request
type BrowserRequest struct {
    URL            string
    ProxyURL       string
    Timeout        time.Duration
    WaitSelector   string        // CSS selector to wait for
    WaitTimeout    time.Duration
    SolveCaptcha   bool
    CaptchaService string // 2captcha, capsolver
}

// BrowserResponse represents the browser result
type BrowserResponse struct {
    HTML          []byte
    FinalURL      string
    CaptchaSolved bool
    RenderTime    time.Duration
    Error         string
}

// BrowserService defines the browser fallback interface
type BrowserService interface {
    // Render loads a page in headless browser and returns HTML
    Render(ctx context.Context, req *BrowserRequest) (*BrowserResponse, error)
    // SolveCaptcha attempts to solve a CAPTCHA on the page
    SolveCaptcha(ctx context.Context, pageHTML []byte, captchaType string) (string, error)
    // GetPoolStatus returns browser pool status
    GetPoolStatus() *BrowserPoolStatus
}

// CaptchaSolver defines the CAPTCHA solving interface
type CaptchaSolver interface {
    // Name returns the solver service name
    Name() string
    // SolveRecaptchaV2 solves reCAPTCHA v2
    SolveRecaptchaV2(ctx context.Context, siteKey, pageURL string) (string, error)
    // SolveRecaptchaV3 solves reCAPTCHA v3
    SolveRecaptchaV3(ctx context.Context, siteKey, pageURL, action string) (string, error)
    // SolveHCaptcha solves hCaptcha
    SolveHCaptcha(ctx context.Context, siteKey, pageURL string) (string, error)
    // GetBalance returns account balance
    GetBalance(ctx context.Context) (float64, error)
}
```

### 6. Parser Service

The Parser Service extracts and normalizes SERP data into Serper-compatible JSON.

```go
// OrganicResult represents a single organic search result
type OrganicResult struct {
    Position   int                    `json:"position"`
    Title      string                 `json:"title"`
    Link       string                 `json:"link"`
    Snippet    string                 `json:"snippet"`
    Sitelinks  []Sitelink             `json:"sitelinks,omitempty"`
    Attributes map[string]interface{} `json:"attributes,omitempty"`
}

// KnowledgeGraph represents knowledge panel data
type KnowledgeGraph struct {
    Title       string                 `json:"title,omitempty"`
    Type        string                 `json:"type,omitempty"`
    Website     string                 `json:"website,omitempty"`
    Description string                 `json:"description,omitempty"`
    Attributes  map[string]interface{} `json:"attributes,omitempty"`
}

// PeopleAlsoAsk represents a PAA question
type PeopleAlsoAsk struct {
    Question string `json:"question"`
    Snippet  string `json:"snippet"`
    Title    string `json:"title"`
    Link     string `json:"link"`
}

// RelatedSearch represents a related search suggestion
type RelatedSearch struct {
    Query string `json:"query"`
}

// SearchParameters echoes the original request parameters
type SearchParameters struct {
    Q           string `json:"q"`
    GL          string `json:"gl,omitempty"`
    HL          string `json:"hl,omitempty"`
    Num         int    `json:"num,omitempty"`
    Type        string `json:"type,omitempty"`
    Engine      string `json:"engine"`
    Autocorrect bool   `json:"autocorrect,omitempty"`
}

// ParserService defines the parser interface
type ParserService interface {
    // Parse extracts search results from raw HTML
    Parse(ctx context.Context, html []byte, provider string) (*SearchResponse, error)
    // Validate checks if the response matches Serper schema
    Validate(response *SearchResponse) error
    // GetSupportedProviders returns list of supported search providers
    GetSupportedProviders() []string
}

// ProviderParser defines provider-specific parsing
type ProviderParser interface {
    // Provider returns the provider name
    Provider() string
    // ParseOrganic extracts organic results
    ParseOrganic(doc *goquery.Document) ([]OrganicResult, error)
    // ParseKnowledgeGraph extracts knowledge panel
    ParseKnowledgeGraph(doc *goquery.Document) (*KnowledgeGraph, error)
    // ParsePeopleAlsoAsk extracts PAA questions
    ParsePeopleAlsoAsk(doc *goquery.Document) ([]PeopleAlsoAsk, error)
    // ParseRelatedSearches extracts related searches
    ParseRelatedSearches(doc *goquery.Document) ([]RelatedSearch, error)
}
```

### 7. Cache Layer Service

The Cache Layer implements multi-level caching with L1 (in-memory) and L2 (Redis).

```go
// CacheConfig holds cache configuration
type CacheConfig struct {
    L1MaxSize     int           `yaml:"l1_max_size"`
    L1DefaultTTL  time.Duration `yaml:"l1_default_ttl"`
    L2DefaultTTL  time.Duration `yaml:"l2_default_ttl"`
    L2RedisURL    string        `yaml:"l2_redis_url"`
    ProviderTTLs  map[string]time.Duration `yaml:"provider_ttls"`
}

// CacheKey represents a cache key with its components
type CacheKey struct {
    Query    string
    Provider string
    Country  string
    Language string
    Num      int
    Type     string
}

// CacheEntry represents a cached item
type CacheEntry struct {
    Key       string          `json:"key"`
    Response  *SearchResponse `json:"response"`
    CreatedAt time.Time       `json:"created_at"`
    ExpiresAt time.Time       `json:"expires_at"`
    HitCount  int64           `json:"hit_count"`
}

// CacheLayer defines the caching interface
type CacheLayer interface {
    // Get retrieves from cache (L1 first, then L2)
    Get(ctx context.Context, key *CacheKey) (*SearchResponse, bool)
    // Set stores in both L1 and L2
    Set(ctx context.Context, key *CacheKey, response *SearchResponse, ttl time.Duration) error
    // Delete removes from both cache levels
    Delete(ctx context.Context, key *CacheKey) error
    // InvalidateByPattern removes entries matching pattern
    InvalidateByPattern(ctx context.Context, pattern string) (int64, error)
    // InvalidateByProvider removes all entries for a provider
    InvalidateByProvider(ctx context.Context, provider string) (int64, error)
    // GetStats returns cache statistics
    GetStats() *CacheStats
}

// CacheStats holds cache statistics
type CacheStats struct {
    L1Size      int64   `json:"l1_size"`
    L1HitRate   float64 `json:"l1_hit_rate"`
    L2Size      int64   `json:"l2_size"`
    L2HitRate   float64 `json:"l2_hit_rate"`
    TotalHits   int64   `json:"total_hits"`
    TotalMisses int64   `json:"total_misses"`
}
```

### 8. Admin Service

The Admin Service provides API key management, metrics, and system control.

```go
// APIKeyInfo represents an API key with its configuration
type APIKeyInfo struct {
    ID            string            `json:"id"`
    Key           string            `json:"key"`
    Name          string            `json:"name"`
    RateLimit     int               `json:"rate_limit"`      // requests per minute
    DailyLimit    int               `json:"daily_limit"`     // requests per day
    Tier          string            `json:"tier"`            // free, pro, enterprise
    Permissions   []string          `json:"permissions"`
    AllowedIPs    []string          `json:"allowed_ips,omitempty"`
    Metadata      map[string]string `json:"metadata,omitempty"`
    CreatedAt     time.Time         `json:"created_at"`
    ExpiresAt     *time.Time        `json:"expires_at,omitempty"`
    Revoked       bool              `json:"revoked"`
    RevokedAt     *time.Time        `json:"revoked_at,omitempty"`
}

// APIKeyUsage tracks usage statistics for an API key
type APIKeyUsage struct {
    KeyID         string    `json:"key_id"`
    TotalRequests int64     `json:"total_requests"`
    SuccessCount  int64     `json:"success_count"`
    FailureCount  int64     `json:"failure_count"`
    CacheHits     int64     `json:"cache_hits"`
    FallbackCount int64     `json:"fallback_count"`
    LastUsed      time.Time `json:"last_used"`
}

// SystemConfig represents runtime configuration
type SystemConfig struct {
    EnabledProviders   []string          `yaml:"enabled_providers"`
    FallbackEnabled    bool              `yaml:"fallback_enabled"`
    FallbackThreshold  int               `yaml:"fallback_threshold"`
    CircuitBreaker     CircuitBreakerCfg `yaml:"circuit_breaker"`
    RateLimits         map[string]int    `yaml:"rate_limits"`
}

// AdminService defines the admin interface
type AdminService interface {
    // CreateAPIKey generates a new API key
    CreateAPIKey(ctx context.Context, config *APIKeyInfo) (*APIKeyInfo, error)
    // GetAPIKey retrieves API key info
    GetAPIKey(ctx context.Context, keyID string) (*APIKeyInfo, error)
    // RevokeAPIKey revokes an API key
    RevokeAPIKey(ctx context.Context, keyID string) error
    // GetAPIKeyUsage retrieves usage statistics
    GetAPIKeyUsage(ctx context.Context, keyID string) (*APIKeyUsage, error)
    // GetSystemConfig retrieves current configuration
    GetSystemConfig(ctx context.Context) (*SystemConfig, error)
    // UpdateSystemConfig updates configuration (hot reload)
    UpdateSystemConfig(ctx context.Context, config *SystemConfig) error
    // GetSystemMetrics retrieves system metrics
    GetSystemMetrics(ctx context.Context) (*SystemMetrics, error)
}
```

### 9. Serper Fallback Client

The Serper client provides the ultimate fallback when all scraping attempts fail.

```go
// SerperClient defines the Serper API fallback interface
type SerperClient interface {
    // Search performs a search via Serper API
    Search(ctx context.Context, req *SearchRequest) (*SearchResponse, error)
    // GetUsage retrieves Serper API usage
    GetUsage(ctx context.Context) (*SerperUsage, error)
    // IsAvailable checks if Serper API is reachable
    IsAvailable(ctx context.Context) bool
}

// SerperUsage tracks Serper API usage
type SerperUsage struct {
    RequestsUsed  int64     `json:"requests_used"`
    RequestsLimit int64     `json:"requests_limit"`
    ResetAt       time.Time `json:"reset_at"`
}
```

## Data Models

### Database Schema (PostgreSQL for Admin Data)

```sql
-- API Keys table
CREATE TABLE api_keys (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    key_hash VARCHAR(64) NOT NULL UNIQUE,
    name VARCHAR(255) NOT NULL,
    tier VARCHAR(50) NOT NULL DEFAULT 'free',
    rate_limit INTEGER NOT NULL DEFAULT 60,
    daily_limit INTEGER NOT NULL DEFAULT 1000,
    permissions JSONB NOT NULL DEFAULT '[]',
    allowed_ips JSONB DEFAULT NULL,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    expires_at TIMESTAMP WITH TIME ZONE DEFAULT NULL,
    revoked BOOLEAN DEFAULT FALSE,
    revoked_at TIMESTAMP WITH TIME ZONE DEFAULT NULL
);

CREATE INDEX idx_api_keys_key_hash ON api_keys(key_hash);
CREATE INDEX idx_api_keys_revoked ON api_keys(revoked) WHERE revoked = FALSE;

-- API Key Usage table (time-series)
CREATE TABLE api_key_usage (
    id BIGSERIAL PRIMARY KEY,
    key_id UUID NOT NULL REFERENCES api_keys(id),
    timestamp TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    requests INTEGER DEFAULT 0,
    success_count INTEGER DEFAULT 0,
    failure_count INTEGER DEFAULT 0,
    cache_hits INTEGER DEFAULT 0,
    fallback_count INTEGER DEFAULT 0,
    avg_latency_ms INTEGER DEFAULT 0
);

CREATE INDEX idx_usage_key_timestamp ON api_key_usage(key_id, timestamp DESC);

-- Proxy Pool table
CREATE TABLE proxies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    provider VARCHAR(100) NOT NULL,
    url VARCHAR(500) NOT NULL,
    type VARCHAR(50) NOT NULL,
    country VARCHAR(10),
    health VARCHAR(50) DEFAULT 'healthy',
    success_rate DECIMAL(5,4) DEFAULT 1.0,
    avg_latency_ms INTEGER DEFAULT 0,
    total_requests INTEGER DEFAULT 0,
    failed_requests INTEGER DEFAULT 0,
    last_used TIMESTAMP WITH TIME ZONE,
    cool_until TIMESTAMP WITH TIME ZONE,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_proxies_provider ON proxies(provider);
CREATE INDEX idx_proxies_health ON proxies(health);
CREATE INDEX idx_proxies_country ON proxies(country);

-- System Configuration table
CREATE TABLE system_config (
    key VARCHAR(255) PRIMARY KEY,
    value JSONB NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_by VARCHAR(255)
);
```

### Redis Data Structures

```
# Job Queue (Redis Streams)
XADD search:jobs:high * job_id {id} payload {json}
XADD search:jobs:normal * job_id {id} payload {json}
XADD search:jobs:low * job_id {id} payload {json}

# Job State (Hash)
HSET job:{job_id} state {state} attempts {n} result {json} error {msg}

# Rate Limiting (Sliding Window)
ZADD ratelimit:{key_id} {timestamp} {request_id}
ZREMRANGEBYSCORE ratelimit:{key_id} 0 {window_start}
ZCARD ratelimit:{key_id}

# Cache L2 (String with TTL)
SET cache:{hash} {json_response} EX {ttl_seconds}

# Proxy Cooldowns (Sorted Set)
ZADD proxy:cooldowns {cool_until_timestamp} {proxy_id}

# Provider Cooldowns (Hash)
HSET provider:cooldowns {provider} {cool_until_timestamp}

# Metrics Counters (HyperLogLog for unique counts)
PFADD metrics:unique_queries:{date} {query_hash}

# Real-time Stats (Hash)
HINCRBY stats:requests total 1
HINCRBY stats:requests cache_hits 1
HINCRBY stats:requests fallbacks 1
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Valid Request Acceptance

*For any* valid API key and well-formed search request, the API Gateway SHALL accept the request and return a response with HTTP status 200 and a valid SearchResponse structure.

**Validates: Requirements 1.1, 1.2**

### Property 2: Invalid Authentication Rejection

*For any* request with a missing, malformed, or invalid API key, the API Gateway SHALL reject the request with HTTP status 401 and an error response.

**Validates: Requirements 1.3**

### Property 3: Rate Limit Enforcement

*For any* API key with rate limit N, when more than N requests are made within the rate limit window, all requests beyond N SHALL receive HTTP status 429.

**Validates: Requirements 1.4**

### Property 4: Cache Hit Consistency

*For any* query that exists in cache, the API Gateway SHALL return the cached result, and the result SHALL be identical to the originally cached response.

**Validates: Requirements 1.5**

### Property 5: Provider Routing

*For any* search request, if a provider is specified, the request SHALL be routed to that provider; otherwise it SHALL be routed to Google. The response's `searchParameters.engine` field SHALL match the provider used.

**Validates: Requirements 1.8**

### Property 6: Serper Schema Compliance

*For any* successful search response, the response SHALL contain all required Serper-compatible fields (`searchParameters`, `organic`) and SHALL validate against the Serper JSON schema.

**Validates: Requirements 1.9, 6.5**

### Property 7: Job Persistence and Delivery

*For any* enqueued job, the job SHALL persist in the queue until either successfully processed or marked as failed after max retries. No job SHALL be lost.

**Validates: Requirements 2.1, 2.2**

### Property 8: Priority Queue Ordering

*For any* set of jobs with different priorities, higher priority jobs SHALL be dequeued before lower priority jobs when workers are available.

**Validates: Requirements 2.3**

### Property 9: Job State Machine

*For any* job, state transitions SHALL follow the valid state machine: pending → processing → (completed | failed). No invalid state transitions SHALL occur.

**Validates: Requirements 2.5**

### Property 10: Exponential Backoff with Jitter

*For any* failed scraping attempt, the retry delay SHALL be calculated as `min(base_delay * 2^attempt + random_jitter, max_delay)`, where jitter is bounded by the configured jitter factor.

**Validates: Requirements 3.2**

### Property 11: Cooldown Respect

*For any* proxy or provider in cooldown, the Worker Scheduler SHALL NOT select that proxy/provider until the cooldown period expires.

**Validates: Requirements 3.3**

### Property 12: Provider Failover

*For any* search request where all proxies for the primary provider are in cooldown, the Worker Scheduler SHALL attempt an alternate provider before triggering fallback.

**Validates: Requirements 3.4**

### Property 13: Fallback Chain Execution

*For any* search request that fails all HTTP scraping attempts, the system SHALL attempt browser fallback, and if that fails, SHALL attempt Serper API fallback. The fallback chain SHALL execute in order: HTTP → Browser → Serper.

**Validates: Requirements 3.6, 3.7, 10.1**

### Property 14: Proxy Selection Criteria

*For any* proxy selection, the selected proxy SHALL have health status "healthy" or "degraded", SHALL NOT be in cooldown, and SHALL match the geographic targeting requirements if specified.

**Validates: Requirements 4.2**

### Property 15: Block Response Handling

*For any* proxy that returns a block response (CAPTCHA, 403, 429), the Scraper Pool SHALL mark it as unhealthy and SHALL NOT select it for subsequent requests until health is restored.

**Validates: Requirements 4.4**

### Property 16: Parser Round-Trip Consistency

*For any* valid SERP HTML input, parsing to SearchResponse, serializing to JSON, and deserializing back SHALL produce a SearchResponse equivalent to the original parsed result.

**Validates: Requirements 6.6**

### Property 17: Multi-Provider Parsing

*For any* valid SERP HTML from Google, Bing, Brave, or DuckDuckGo, the Parser Service SHALL successfully extract organic results into the normalized Serper format.

**Validates: Requirements 6.2, 6.3**

### Property 18: Cache Hierarchy Behavior

*For any* cache lookup, if L1 contains the key, L2 SHALL NOT be queried. If L1 misses but L2 hits, the result SHALL be populated into L1 before returning.

**Validates: Requirements 7.2, 7.3**

### Property 19: Cache Key Determinism

*For any* two cache key inputs with identical query parameters, the generated cache key hash SHALL be identical (consistent hashing).

**Validates: Requirements 7.5**

### Property 20: LRU Eviction

*For any* cache at capacity, when a new entry is added, the least recently used entry SHALL be evicted.

**Validates: Requirements 7.6**

### Property 21: Comprehensive Metrics Emission

*For any* completed job (success or failure), metrics SHALL be emitted for: job duration, success/failure status, retry count, cache hit/miss, proxy used, and provider used.

**Validates: Requirements 3.5, 8.2**

### Property 22: API Key Revocation Immediacy

*For any* revoked API key, all subsequent requests using that key SHALL be rejected with HTTP status 401 within the configured propagation window (default: immediate).

**Validates: Requirements 9.6**

### Property 23: Fallback Result Caching

*For any* search result obtained via Serper fallback, the result SHALL be cached using the same caching rules as scraped results.

**Validates: Requirements 10.3**

### Property 24: Provider Weight Adaptation

*For any* proxy provider with failure rate exceeding the configured threshold, the selection weight for that provider's proxies SHALL be reduced proportionally to the failure rate.

**Validates: Requirements 11.5**

### Property 25: Service Unavailable Response

*For any* request where all fallback options (scraping, browser, Serper) are unavailable, the system SHALL return HTTP status 503 with a structured error containing retry guidance.

**Validates: Requirements 10.5**

## Error Handling

### Error Categories

| Category       | HTTP Status | Error Code             | Description                             |
| -------------- | ----------- | ---------------------- | --------------------------------------- |
| Authentication | 401         | `AUTH_INVALID_KEY`     | Invalid or missing API key              |
| Authentication | 401         | `AUTH_KEY_REVOKED`     | API key has been revoked                |
| Authorization  | 403         | `AUTH_IP_NOT_ALLOWED`  | Request from non-whitelisted IP         |
| Rate Limiting  | 429         | `RATE_LIMIT_EXCEEDED`  | Rate limit exceeded                     |
| Validation     | 400         | `VALIDATION_ERROR`     | Invalid request parameters              |
| Provider       | 502         | `PROVIDER_UNAVAILABLE` | Search provider temporarily unavailable |
| Scraping       | 502         | `SCRAPE_BLOCKED`       | Request blocked by search provider      |
| Parsing        | 500         | `PARSE_ERROR`          | Failed to parse SERP HTML               |
| Timeout        | 504         | `REQUEST_TIMEOUT`      | Request exceeded timeout                |
| Service        | 503         | `SERVICE_UNAVAILABLE`  | All fallbacks exhausted                 |
| Internal       | 500         | `INTERNAL_ERROR`       | Unexpected internal error               |

### Error Response Format

```go
type ErrorResponse struct {
    Error   ErrorDetail `json:"error"`
    TraceID string      `json:"trace_id"`
}

type ErrorDetail struct {
    Code       string            `json:"code"`
    Message    string            `json:"message"`
    Details    map[string]string `json:"details,omitempty"`
    RetryAfter int               `json:"retry_after,omitempty"` // seconds
}
```

### Circuit Breaker Configuration

```go
type CircuitBreakerConfig struct {
    // Failure threshold to open circuit
    FailureThreshold int `yaml:"failure_threshold"` // default: 5
    // Success threshold to close circuit
    SuccessThreshold int `yaml:"success_threshold"` // default: 3
    // Time to wait before half-open
    Timeout time.Duration `yaml:"timeout"` // default: 30s
    // Sliding window size for failure counting
    WindowSize int `yaml:"window_size"` // default: 10
}
```

### Retry Strategy

```go
type RetryConfig struct {
    MaxAttempts     int           `yaml:"max_attempts"`      // default: 3
    BaseDelay       time.Duration `yaml:"base_delay"`        // default: 1s
    MaxDelay        time.Duration `yaml:"max_delay"`         // default: 30s
    JitterFactor    float64       `yaml:"jitter_factor"`     // default: 0.2
    RetryableErrors []string      `yaml:"retryable_errors"`  // error codes to retry
}

// CalculateBackoff returns the delay for the given attempt
func CalculateBackoff(attempt int, config *RetryConfig) time.Duration {
    delay := float64(config.BaseDelay) * math.Pow(2, float64(attempt))
    if delay > float64(config.MaxDelay) {
        delay = float64(config.MaxDelay)
    }
    jitter := delay * config.JitterFactor * (rand.Float64()*2 - 1)
    return time.Duration(delay + jitter)
}
```

## Testing Strategy

### Dual Testing Approach

This system requires both unit tests and property-based tests for comprehensive coverage:

- **Unit tests**: Verify specific examples, edge cases, integration points, and error conditions
- **Property tests**: Verify universal properties hold across all valid inputs using randomized testing

### Property-Based Testing Framework

**Framework**: [gopter](https://github.com/leanovate/gopter) - Property-based testing for Go

**Configuration**:
- Minimum 100 iterations per property test
- Seed logging for reproducibility
- Shrinking enabled for minimal counterexamples

**Test Annotation Format**:
```go
// Feature: search-infrastructure, Property N: [Property Title]
// Validates: Requirements X.Y, X.Z
func TestProperty_N_PropertyTitle(t *testing.T) {
    properties := gopter.NewProperties(gopter.DefaultTestParameters())
    // ... property definition
}
```

### Test Categories

#### 1. API Gateway Tests

**Unit Tests**:
- Request validation with various invalid inputs
- Middleware chain execution order
- Response serialization edge cases

**Property Tests**:
- Property 1: Valid Request Acceptance
- Property 2: Invalid Authentication Rejection
- Property 3: Rate Limit Enforcement
- Property 4: Cache Hit Consistency
- Property 5: Provider Routing
- Property 6: Serper Schema Compliance

#### 2. Job Broker Tests

**Unit Tests**:
- Redis Stream operations
- Consumer group management
- Job serialization/deserialization

**Property Tests**:
- Property 7: Job Persistence and Delivery
- Property 8: Priority Queue Ordering
- Property 9: Job State Machine

#### 3. Worker Scheduler Tests

**Unit Tests**:
- Backoff calculation edge cases
- Cooldown expiration handling
- Provider selection with empty pools

**Property Tests**:
- Property 10: Exponential Backoff with Jitter
- Property 11: Cooldown Respect
- Property 12: Provider Failover
- Property 13: Fallback Chain Execution

#### 4. Scraper Pool Tests

**Unit Tests**:
- Proxy URL parsing
- TLS fingerprint configuration
- HTTP client timeout handling

**Property Tests**:
- Property 14: Proxy Selection Criteria
- Property 15: Block Response Handling
- Property 24: Provider Weight Adaptation

#### 5. Parser Service Tests

**Unit Tests**:
- Individual provider parser edge cases
- Malformed HTML handling
- Empty result handling

**Property Tests**:
- Property 16: Parser Round-Trip Consistency
- Property 17: Multi-Provider Parsing

#### 6. Cache Layer Tests

**Unit Tests**:
- TTL expiration behavior
- Redis connection failure handling
- Cache key collision handling

**Property Tests**:
- Property 18: Cache Hierarchy Behavior
- Property 19: Cache Key Determinism
- Property 20: LRU Eviction

#### 7. Admin Service Tests

**Unit Tests**:
- API key generation uniqueness
- Configuration validation
- Metrics endpoint format

**Property Tests**:
- Property 21: Comprehensive Metrics Emission
- Property 22: API Key Revocation Immediacy

#### 8. Integration Tests

**End-to-End Flows**:
- Full search request flow (cache miss → scrape → parse → cache → respond)
- Fallback chain execution (HTTP fail → browser fail → Serper)
- Rate limiting across multiple requests
- Async job polling flow

**Property Tests**:
- Property 23: Fallback Result Caching
- Property 25: Service Unavailable Response

### Test Data Generators

```go
// Generator for valid SearchRequest
func GenSearchRequest() gopter.Gen {
    return gopter.CombineGens(
        gen.AlphaString().SuchThat(func(s string) bool { return len(s) > 0 && len(s) <= 2048 }),
        gen.OneConstOf("us", "uk", "de", "fr", ""),
        gen.OneConstOf("en", "es", "de", "fr", ""),
        gen.IntRange(1, 100),
        gen.Bool(),
        gen.OneConstOf("web", "images", "news", ""),
        gen.OneConstOf("google", "bing", "brave", "duckduckgo", ""),
    ).Map(func(values []interface{}) SearchRequest {
        return SearchRequest{
            Q:           values[0].(string),
            GL:          values[1].(string),
            HL:          values[2].(string),
            Num:         values[3].(int),
            Autocorrect: values[4].(bool),
            Type:        values[5].(string),
            Provider:    values[6].(string),
        }
    })
}

// Generator for valid Proxy
func GenProxy() gopter.Gen {
    return gopter.CombineGens(
        gen.UUID(),
        gen.OneConstOf("provider1", "provider2", "provider3"),
        gen.OneConstOf("residential", "datacenter"),
        gen.OneConstOf("us", "uk", "de"),
        gen.OneConstOf("healthy", "degraded"),
    ).Map(func(values []interface{}) *Proxy {
        return &Proxy{
            ID:       values[0].(string),
            Provider: values[1].(string),
            Type:     ProxyType(values[2].(string)),
            Country:  values[3].(string),
            Health:   ProxyHealth(values[4].(string)),
        }
    })
}
```

### Mocking Strategy

**External Dependencies to Mock**:
- Redis (use miniredis for unit tests)
- PostgreSQL (use pgxmock or testcontainers)
- External proxy providers (mock HTTP responses)
- Serper API (mock HTTP responses)
- CAPTCHA solving services (mock responses)

**Integration Test Dependencies**:
- Use testcontainers for Redis and PostgreSQL
- Use httptest for mocking external HTTP services
- Use chromedp with headless Chrome for browser tests
