# Implementation Plan: Search Infrastructure

## Overview

This implementation plan breaks down the search infrastructure into incremental, testable tasks. Each task builds on previous work, ensuring no orphaned code. The plan prioritizes core functionality first (API Gateway, Job Broker, Worker) before adding advanced features (Browser fallback, CAPTCHA solving).

## Tasks

- [ ] 1. Project Setup and Core Interfaces
  - [ ] 1.1 Initialize Go module and project structure
    - Create `go.mod` with module name `search-infra`
    - Set up directory structure: `cmd/`, `internal/`, `pkg/`, `configs/`, `scripts/`
    - Add core dependencies: fiber, redis, zerolog, gopter
    - _Requirements: All_

  - [ ] 1.2 Define core domain types and interfaces
    - Create `internal/domain/types.go` with SearchRequest, SearchResponse, OrganicResult, KnowledgeGraph, etc.
    - Create `internal/domain/errors.go` with error types and codes
    - Create `internal/domain/interfaces.go` with all service interfaces
    - _Requirements: 1.2, 1.9, 6.3_

  - [ ]* 1.3 Write property test for SearchRequest validation
    - **Property 1: Valid Request Acceptance**
    - **Validates: Requirements 1.1, 1.2**

- [ ] 2. Cache Layer Implementation
  - [ ] 2.1 Implement cache key generation
    - Create `internal/cache/key.go` with consistent hashing for cache keys
    - Implement CacheKey struct and Hash() method
    - _Requirements: 7.5_

  - [ ]* 2.2 Write property test for cache key determinism
    - **Property 19: Cache Key Determinism**
    - **Validates: Requirements 7.5**

  - [ ] 2.3 Implement L1 in-memory cache
    - Create `internal/cache/l1.go` using go-cache
    - Implement Get, Set, Delete with TTL support
    - Implement LRU eviction when capacity exceeded
    - _Requirements: 7.1, 7.6_

  - [ ]* 2.4 Write property test for LRU eviction
    - **Property 20: LRU Eviction**
    - **Validates: Requirements 7.6**

  - [ ] 2.5 Implement L2 Redis cache
    - Create `internal/cache/l2.go` with Redis client
    - Implement Get, Set, Delete with TTL support
    - Implement pattern-based invalidation
    - _Requirements: 7.1, 7.7_

  - [ ] 2.6 Implement cache layer orchestration
    - Create `internal/cache/layer.go` combining L1 and L2
    - Implement L1-first lookup with L2 fallback and L1 population
    - Implement provider-specific TTL configuration
    - _Requirements: 7.2, 7.3, 7.4_

  - [ ]* 2.7 Write property test for cache hierarchy behavior
    - **Property 18: Cache Hierarchy Behavior**
    - **Validates: Requirements 7.2, 7.3**

- [ ] 3. Checkpoint - Cache Layer Complete
  - Ensure all cache tests pass, ask the user if questions arise.

- [ ] 4. Job Broker Implementation
  - [ ] 4.1 Implement job data structures
    - Create `internal/broker/job.go` with Job struct and JobState enum
    - Implement job serialization/deserialization
    - _Requirements: 2.5_

  - [ ] 4.2 Implement Redis Streams job broker
    - Create `internal/broker/broker.go` with Redis Streams integration
    - Implement Enqueue with priority queues (high, normal, low)
    - Implement Dequeue with consumer groups
    - Implement Acknowledge and Fail methods
    - _Requirements: 2.1, 2.2, 2.3_

  - [ ]* 4.3 Write property test for job persistence
    - **Property 7: Job Persistence and Delivery**
    - **Validates: Requirements 2.1, 2.2**

  - [ ]* 4.4 Write property test for priority queue ordering
    - **Property 8: Priority Queue Ordering**
    - **Validates: Requirements 2.3**

  - [ ] 4.5 Implement job state machine
    - Create `internal/broker/state.go` with state transition validation
    - Implement GetJob for status retrieval
    - Implement GetQueueDepth for backpressure
    - _Requirements: 2.4, 2.5, 2.6_

  - [ ]* 4.6 Write property test for job state machine
    - **Property 9: Job State Machine**
    - **Validates: Requirements 2.5**

- [ ] 5. Checkpoint - Job Broker Complete
  - Ensure all broker tests pass, ask the user if questions arise.

- [ ] 6. Parser Service Implementation
  - [ ] 6.1 Implement base parser interface
    - Create `internal/parser/parser.go` with ParserService interface
    - Create `internal/parser/provider.go` with ProviderParser interface
    - _Requirements: 6.1, 6.2_

  - [ ] 6.2 Implement Google SERP parser
    - Create `internal/parser/google.go` with Google-specific selectors
    - Implement ParseOrganic, ParseKnowledgeGraph, ParsePeopleAlsoAsk, ParseRelatedSearches
    - _Requirements: 6.2, 6.3_

  - [ ] 6.3 Implement Bing SERP parser
    - Create `internal/parser/bing.go` with Bing-specific selectors
    - Implement all parse methods for Bing format
    - _Requirements: 6.2, 6.3_

  - [ ] 6.4 Implement Brave and DuckDuckGo parsers
    - Create `internal/parser/brave.go` and `internal/parser/duckduckgo.go`
    - Implement all parse methods for each provider
    - _Requirements: 6.2, 6.3_

  - [ ] 6.5 Implement parser orchestration and validation
    - Create `internal/parser/service.go` combining all providers
    - Implement Serper schema validation
    - Implement error handling with raw HTML preservation
    - _Requirements: 6.4, 6.5, 6.7_

  - [ ]* 6.6 Write property test for parser round-trip consistency
    - **Property 16: Parser Round-Trip Consistency**
    - **Validates: Requirements 6.6**

  - [ ]* 6.7 Write property test for multi-provider parsing
    - **Property 17: Multi-Provider Parsing**
    - **Validates: Requirements 6.2, 6.3**

- [ ] 7. Checkpoint - Parser Service Complete
  - Ensure all parser tests pass, ask the user if questions arise.

- [ ] 8. Scraper Pool Implementation
  - [ ] 8.1 Implement proxy data structures
    - Create `internal/scraper/proxy.go` with Proxy struct and health states
    - Implement proxy provider interface
    - _Requirements: 4.1, 11.1_

  - [ ] 8.2 Implement proxy pool management
    - Create `internal/scraper/pool.go` with proxy pool
    - Implement AddProxy, RemoveProxy, GetProxyStats
    - Implement health tracking and cooldown management
    - _Requirements: 4.1, 4.4, 11.3_

  - [ ] 8.3 Implement proxy selection algorithm
    - Create `internal/scraper/selector.go` with weighted selection
    - Consider health, cooldown, geographic targeting, provider weight
    - Implement adaptive weight reduction for failing providers
    - _Requirements: 4.2, 11.4, 11.5_

  - [ ]* 8.4 Write property test for proxy selection criteria
    - **Property 14: Proxy Selection Criteria**
    - **Validates: Requirements 4.2**

  - [ ]* 8.5 Write property test for provider weight adaptation
    - **Property 24: Provider Weight Adaptation**
    - **Validates: Requirements 11.5**

  - [ ] 8.6 Implement HTTP fetcher with TLS fingerprinting
    - Create `internal/scraper/fetcher.go` using azuretls-client
    - Implement TLS fingerprint spoofing (JA3/JA4)
    - Implement configurable headers and user agents per provider
    - _Requirements: 4.3, 4.5, 4.7_

  - [ ] 8.7 Implement block detection and proxy rotation
    - Create `internal/scraper/detector.go` for block detection
    - Implement CAPTCHA, 403, 429 detection
    - Implement automatic proxy rotation on blocks/timeouts
    - _Requirements: 4.4, 4.6_

  - [ ]* 8.8 Write property test for block response handling
    - **Property 15: Block Response Handling**
    - **Validates: Requirements 4.4**

- [ ] 9. Checkpoint - Scraper Pool Complete
  - Ensure all scraper tests pass, ask the user if questions arise.

- [ ] 10. Worker Scheduler Implementation
  - [ ] 10.1 Implement retry logic with exponential backoff
    - Create `internal/worker/retry.go` with backoff calculation
    - Implement jitter factor for randomization
    - _Requirements: 3.2_

  - [ ]* 10.2 Write property test for exponential backoff
    - **Property 10: Exponential Backoff with Jitter**
    - **Validates: Requirements 3.2**

  - [ ] 10.3 Implement cooldown manager
    - Create `internal/worker/cooldown.go` for proxy and provider cooldowns
    - Implement cooldown tracking and expiration
    - _Requirements: 3.3_

  - [ ]* 10.4 Write property test for cooldown respect
    - **Property 11: Cooldown Respect**
    - **Validates: Requirements 3.3**

  - [ ] 10.5 Implement provider selector with failover
    - Create `internal/worker/provider.go` for provider selection
    - Implement failover to alternate providers when primary is in cooldown
    - _Requirements: 3.4_

  - [ ]* 10.6 Write property test for provider failover
    - **Property 12: Provider Failover**
    - **Validates: Requirements 3.4**

  - [ ] 10.7 Implement worker scheduler core
    - Create `internal/worker/scheduler.go` with job processing loop
    - Implement job pulling, assignment to scrapers, result handling
    - Implement metrics emission for job processing
    - _Requirements: 3.1, 3.5_

  - [ ]* 10.8 Write property test for comprehensive metrics
    - **Property 21: Comprehensive Metrics Emission**
    - **Validates: Requirements 3.5, 8.2**

- [ ] 11. Checkpoint - Worker Scheduler Complete
  - Ensure all worker tests pass, ask the user if questions arise.

- [ ] 12. Browser Fallback Service Implementation
  - [ ] 12.1 Implement browser pool management
    - Create `internal/browser/pool.go` with chromedp browser pool
    - Implement browser instance lifecycle management
    - Implement resource limits and timeouts
    - _Requirements: 5.6_

  - [ ] 12.2 Implement stealth browser configuration
    - Create `internal/browser/stealth.go` with anti-detection techniques
    - Implement WebDriver detection bypass
    - Implement proxy routing for browser requests
    - _Requirements: 5.3, 5.4_

  - [ ] 12.3 Implement page rendering
    - Create `internal/browser/render.go` with page loading and waiting
    - Implement HTML extraction after JavaScript rendering
    - _Requirements: 5.1, 5.5_

  - [ ] 12.4 Implement CAPTCHA solver integration
    - Create `internal/browser/captcha.go` with solver interface
    - Implement 2Captcha integration
    - Implement CapSolver integration
    - _Requirements: 5.2_

- [ ] 13. Serper Fallback Client Implementation
  - [ ] 13.1 Implement Serper API client
    - Create `internal/fallback/serper.go` with HTTP client
    - Implement Search method with Serper API
    - Implement usage tracking and availability check
    - _Requirements: 10.1, 10.2_

  - [ ] 13.2 Implement fallback chain orchestration
    - Create `internal/worker/fallback.go` integrating browser and Serper
    - Implement fallback chain: HTTP → Browser → Serper
    - Implement fallback result caching
    - _Requirements: 3.6, 3.7, 10.1, 10.3_

  - [ ]* 13.3 Write property test for fallback chain execution
    - **Property 13: Fallback Chain Execution**
    - **Validates: Requirements 3.6, 3.7, 10.1**

  - [ ]* 13.4 Write property test for fallback result caching
    - **Property 23: Fallback Result Caching**
    - **Validates: Requirements 10.3**

  - [ ]* 13.5 Write property test for service unavailable response
    - **Property 25: Service Unavailable Response**
    - **Validates: Requirements 10.5**

- [ ] 14. Checkpoint - Fallback Services Complete
  - Ensure all fallback tests pass, ask the user if questions arise.

- [ ] 15. API Gateway Implementation
  - [ ] 15.1 Implement API key validation middleware
    - Create `internal/gateway/auth.go` with API key validation
    - Implement key lookup and validation
    - _Requirements: 1.1, 1.3_

  - [ ]* 15.2 Write property test for invalid authentication rejection
    - **Property 2: Invalid Authentication Rejection**
    - **Validates: Requirements 1.3**

  - [ ] 15.3 Implement rate limiting middleware
    - Create `internal/gateway/ratelimit.go` with sliding window rate limiting
    - Implement per-key rate limits using Redis
    - _Requirements: 1.4_

  - [ ]* 15.4 Write property test for rate limit enforcement
    - **Property 3: Rate Limit Enforcement**
    - **Validates: Requirements 1.4**

  - [ ] 15.5 Implement cache middleware
    - Create `internal/gateway/cache.go` with cache lookup middleware
    - Implement cache hit fast path
    - _Requirements: 1.5_

  - [ ]* 15.6 Write property test for cache hit consistency
    - **Property 4: Cache Hit Consistency**
    - **Validates: Requirements 1.5**

  - [ ] 15.7 Implement search handler
    - Create `internal/gateway/handler.go` with search endpoint
    - Implement sync and async modes
    - Implement provider routing
    - _Requirements: 1.6, 1.7, 1.8_

  - [ ]* 15.8 Write property test for provider routing
    - **Property 5: Provider Routing**
    - **Validates: Requirements 1.8**

  - [ ] 15.9 Implement response serialization
    - Create `internal/gateway/response.go` with Serper-compatible serialization
    - Implement schema validation before response
    - _Requirements: 1.9_

  - [ ]* 15.10 Write property test for Serper schema compliance
    - **Property 6: Serper Schema Compliance**
    - **Validates: Requirements 1.9, 6.5**

  - [ ] 15.11 Wire up Fiber application
    - Create `cmd/api/main.go` with Fiber app setup
    - Wire all middleware and handlers
    - Implement graceful shutdown
    - _Requirements: 1.1_

- [ ] 16. Checkpoint - API Gateway Complete
  - Ensure all gateway tests pass, ask the user if questions arise.

- [ ] 17. Admin Service Implementation
  - [ ] 17.1 Implement API key management
    - Create `internal/admin/apikey.go` with key generation and management
    - Implement CreateAPIKey, GetAPIKey, RevokeAPIKey
    - Implement usage tracking
    - _Requirements: 9.1, 9.2_

  - [ ]* 17.2 Write property test for API key revocation immediacy
    - **Property 22: API Key Revocation Immediacy**
    - **Validates: Requirements 9.6**

  - [ ] 17.3 Implement system configuration management
    - Create `internal/admin/config.go` with hot-reload support
    - Implement provider enable/disable
    - Implement fallback threshold configuration
    - _Requirements: 9.3, 9.5, 10.4_

  - [ ] 17.4 Implement proxy pool management API
    - Create `internal/admin/proxy.go` with proxy management endpoints
    - Implement add, remove, health check operations
    - _Requirements: 9.4_

  - [ ] 17.5 Implement metrics and observability
    - Create `internal/admin/metrics.go` with Prometheus metrics
    - Implement metrics endpoints
    - Implement structured logging with correlation IDs
    - _Requirements: 8.1, 8.2, 8.3_

  - [ ] 17.6 Implement alerting
    - Create `internal/admin/alerts.go` with threshold-based alerting
    - Implement error rate monitoring
    - _Requirements: 8.4_

  - [ ] 17.7 Wire up admin API
    - Create `cmd/admin/main.go` with admin Fiber app
    - Wire all admin endpoints
    - _Requirements: 9.1-9.6_

- [ ] 18. Checkpoint - Admin Service Complete
  - Ensure all admin tests pass, ask the user if questions arise.

- [ ] 19. Database Setup and Migrations
  - [ ] 19.1 Create PostgreSQL migrations
    - Create `migrations/` directory with SQL migration files
    - Implement api_keys, api_key_usage, proxies, system_config tables
    - _Requirements: 9.1, 9.2, 11.3_

  - [ ] 19.2 Implement database connection and repository
    - Create `internal/repository/postgres.go` with connection pool
    - Implement repository interfaces for all tables
    - _Requirements: 9.1, 9.2_

- [ ] 20. Integration and End-to-End Testing
  - [ ] 20.1 Create integration test infrastructure
    - Set up testcontainers for Redis and PostgreSQL
    - Create test fixtures and helpers
    - _Requirements: All_

  - [ ]* 20.2 Write integration tests for full search flow
    - Test cache miss → scrape → parse → cache → respond flow
    - Test async job polling flow
    - _Requirements: 1.1-1.9_

  - [ ]* 20.3 Write integration tests for fallback chain
    - Test HTTP fail → browser fail → Serper flow
    - Test fallback metrics and caching
    - _Requirements: 3.6, 3.7, 10.1-10.5_

- [ ] 21. Configuration and Deployment
  - [ ] 21.1 Create configuration files
    - Create `configs/config.yaml` with all service configurations
    - Create `configs/config.example.yaml` as template
    - _Requirements: All_

  - [ ] 21.2 Create Docker setup
    - Create `Dockerfile` for API and worker services
    - Create `docker-compose.yaml` for local development
    - _Requirements: All_

- [ ] 22. Final Checkpoint - All Tests Pass
  - Ensure all tests pass, ask the user if questions arise.
  - Verify all 25 correctness properties are covered by tests.

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation
- Property tests validate universal correctness properties
- Unit tests validate specific examples and edge cases
- The implementation order prioritizes core functionality (cache, broker, parser, scraper, worker) before the API gateway to ensure all dependencies are ready
