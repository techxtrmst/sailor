# Requirements Document

## Introduction

This document defines the requirements for a self-hosted search infrastructure that serves as a cost-effective alternative to Serper API. The system will handle SERP (Search Engine Results Page) scraping across multiple search providers (Google, Bing, Brave, DuckDuckGo) with intelligent proxy management, caching, and fallback mechanisms. The architecture prioritizes high concurrency, fault tolerance, and graceful degradation with Serper as the ultimate fallback.

## Glossary

- **API_Gateway**: The edge service handling client requests, authentication, rate limiting, and request routing
- **Job_Broker**: The message queue system managing job distribution, retries, and delivery guarantees
- **Worker_Scheduler**: The service responsible for job execution, retry logic, and scraper pool coordination
- **Scraper_Pool**: The collection of HTTP fetchers with proxy rotation and TLS fingerprinting capabilities
- **Browser_Service**: The headless browser fallback service for JavaScript rendering and CAPTCHA handling
- **Parser_Service**: The service responsible for HTML parsing and JSON normalization
- **Cache_Layer**: The multi-level caching system (L1 in-memory, L2 Redis)
- **Admin_Service**: The administrative interface for API key management, metrics, and system control
- **Proxy_Provider**: An external service supplying residential or datacenter proxy IPs
- **Search_Provider**: A search engine (Google, Bing, Brave, DuckDuckGo) being scraped
- **SERP**: Search Engine Results Page - the HTML response from a search query
- **TLS_Fingerprint**: The unique signature of a TLS handshake used for bot detection
- **JA3_Hash**: A method of fingerprinting TLS client configurations

## Requirements

### Requirement 1: API Gateway and Request Handling

**User Story:** As an API consumer, I want to submit search queries through a REST API that mirrors the Serper API signature, so that I can use this service as a drop-in replacement.

#### Acceptance Criteria

1. WHEN a client submits a POST request to `/search` with a valid API key in the `X-API-KEY` header, THE API_Gateway SHALL accept the request and return search results
2. THE API_Gateway SHALL accept a JSON request body with fields: `q` (query), `gl` (country code), `hl` (language code), `num` (number of results), `autocorrect` (boolean), and `type` (search type)
3. WHEN a client submits a request without an API key or with an invalid key, THE API_Gateway SHALL reject the request with a 401 Unauthorized response
4. WHEN a client exceeds their rate limit, THE API_Gateway SHALL reject the request with a 429 Too Many Requests response
5. WHEN a cached result exists for the query, THE API_Gateway SHALL return the cached result immediately
6. WHEN no cached result exists, THE API_Gateway SHALL enqueue the job and return results synchronously by default
7. THE API_Gateway SHALL support an optional `async=true` parameter to return a job ID for polling instead
8. WHEN a request specifies a search provider via `provider` field, THE API_Gateway SHALL route to that provider; otherwise it SHALL use Google as default
9. THE API_Gateway SHALL return responses in Serper-compatible JSON format with fields: `searchParameters`, `organic`, `knowledgeGraph`, `peopleAlsoAsk`, `relatedSearches`

### Requirement 2: Job Queue and Message Broker

**User Story:** As a system operator, I want search jobs to be queued and processed reliably, so that burst traffic doesn't overwhelm the scrapers.

#### Acceptance Criteria

1. WHEN a job is enqueued, THE Job_Broker SHALL persist the job with at-least-once delivery guarantee
2. WHEN a worker fails to process a job, THE Job_Broker SHALL re-queue the job for retry
3. THE Job_Broker SHALL support priority queues for different API key tiers
4. WHEN the queue depth exceeds a threshold, THE Job_Broker SHALL emit backpressure signals to the API_Gateway
5. THE Job_Broker SHALL track job state transitions (pending, processing, completed, failed)
6. WHEN a job exceeds maximum retry attempts, THE Job_Broker SHALL mark it as failed and trigger fallback

### Requirement 3: Worker and Job Scheduling

**User Story:** As a system operator, I want workers to process jobs with intelligent retry and backoff, so that we maximize success rate while respecting rate limits.

#### Acceptance Criteria

1. WHEN a worker pulls a job, THE Worker_Scheduler SHALL assign it to an available scraper from the pool
2. WHEN a scraper fails, THE Worker_Scheduler SHALL retry with exponential backoff and jitter
3. THE Worker_Scheduler SHALL track cooldown periods per proxy and per search provider
4. WHEN all scrapers for a provider are in cooldown, THE Worker_Scheduler SHALL try an alternate provider
5. THE Worker_Scheduler SHALL emit metrics for job duration, success rate, and retry counts
6. WHEN a job fails after all retries, THE Worker_Scheduler SHALL trigger the browser fallback service
7. IF the browser fallback also fails, THEN THE Worker_Scheduler SHALL trigger the Serper API fallback

### Requirement 4: Scraper and HTTP Fetching

**User Story:** As a system operator, I want HTTP fetching to use rotating proxies with TLS fingerprint spoofing, so that requests appear as legitimate browser traffic.

#### Acceptance Criteria

1. THE Scraper_Pool SHALL maintain a pool of proxies from multiple providers
2. WHEN selecting a proxy, THE Scraper_Pool SHALL consider proxy health, cooldown status, and geographic targeting
3. THE Scraper_Pool SHALL spoof TLS fingerprints (JA3/JA4) to mimic real browsers
4. WHEN a proxy returns a block response (CAPTCHA, 403, 429), THE Scraper_Pool SHALL mark it as unhealthy and rotate
5. THE Scraper_Pool SHALL capture raw HTML responses for downstream parsing
6. WHEN a request times out, THE Scraper_Pool SHALL retry with a different proxy
7. THE Scraper_Pool SHALL support configurable request headers and user agents per search provider

### Requirement 5: Browser Fallback Service

**User Story:** As a system operator, I want a headless browser fallback for JavaScript-heavy pages and CAPTCHAs, so that we can handle edge cases that HTTP fetching cannot.

#### Acceptance Criteria

1. WHEN the HTTP scraper fails with a CAPTCHA or JavaScript challenge, THE Browser_Service SHALL render the page in a headless browser
2. THE Browser_Service SHALL integrate with CAPTCHA solving services (2Captcha, CapSolver) for automated solving
3. THE Browser_Service SHALL use stealth techniques to avoid headless browser detection
4. THE Browser_Service SHALL support proxy routing for browser requests
5. WHEN the browser service successfully retrieves content, THE Browser_Service SHALL return raw HTML to the parser
6. THE Browser_Service SHALL enforce timeouts and resource limits per request

### Requirement 6: Parser and Normalizer

**User Story:** As an API consumer, I want search results in a Serper-compatible JSON schema, so that I can use this service as a drop-in replacement for Serper.

#### Acceptance Criteria

1. WHEN raw HTML is received, THE Parser_Service SHALL extract search results into a Serper-compatible JSON schema
2. THE Parser_Service SHALL support parsing for Google, Bing, Brave, and DuckDuckGo SERP formats
3. THE Parser_Service SHALL extract and normalize to Serper format: `organic` (array with title, link, snippet, position, sitelinks, attributes), `knowledgeGraph` (title, type, website, description, attributes), `peopleAlsoAsk` (question, snippet, title, link), `relatedSearches` (query)
4. WHEN parsing fails, THE Parser_Service SHALL return a structured error with the raw HTML for debugging
5. THE Parser_Service SHALL validate output against the Serper JSON schema before returning
6. FOR ALL valid SERP HTML inputs, parsing then serializing to JSON then deserializing SHALL produce equivalent structured data (round-trip property)
7. THE Parser_Service SHALL include `searchParameters` in the response echoing the original query parameters

### Requirement 7: Multi-Level Caching

**User Story:** As a system operator, I want search results cached at multiple levels, so that we minimize redundant scraping and reduce latency.

#### Acceptance Criteria

1. THE Cache_Layer SHALL implement L1 (in-memory) and L2 (Redis) caching
2. WHEN a cache hit occurs at L1, THE Cache_Layer SHALL return immediately without checking L2
3. WHEN a cache miss occurs at L1 but hit at L2, THE Cache_Layer SHALL populate L1 and return
4. THE Cache_Layer SHALL support configurable TTL per search provider and query type
5. THE Cache_Layer SHALL use consistent hashing for cache key generation from query parameters
6. WHEN cache capacity is exceeded, THE Cache_Layer SHALL evict entries using LRU policy
7. THE Cache_Layer SHALL support cache invalidation by key pattern or provider

### Requirement 8: Observability and Metrics

**User Story:** As a system operator, I want comprehensive metrics and logging, so that I can monitor system health and debug issues.

#### Acceptance Criteria

1. THE Admin_Service SHALL expose Prometheus-compatible metrics endpoints
2. THE Admin_Service SHALL track: request latency, success/failure rates, cache hit rates, proxy health, queue depth
3. THE Admin_Service SHALL provide structured logging with correlation IDs across services
4. WHEN error rates exceed thresholds, THE Admin_Service SHALL emit alerts
5. THE Admin_Service SHALL provide a dashboard for real-time system status

### Requirement 9: Administrative Control

**User Story:** As an administrator, I want to manage API keys, view usage statistics, and control system behavior, so that I can operate the service effectively.

#### Acceptance Criteria

1. THE Admin_Service SHALL provide API key generation with configurable rate limits and permissions
2. THE Admin_Service SHALL track usage per API key (requests, bandwidth, success rate)
3. THE Admin_Service SHALL allow enabling/disabling specific search providers
4. THE Admin_Service SHALL allow manual proxy pool management (add, remove, health check)
5. THE Admin_Service SHALL provide configuration hot-reload without service restart
6. WHEN an API key is revoked, THE Admin_Service SHALL immediately reject requests using that key

### Requirement 10: Fallback and Resilience

**User Story:** As a system operator, I want graceful degradation with Serper as the ultimate fallback, so that we maintain service quality even when scraping fails.

#### Acceptance Criteria

1. WHEN all scraping attempts fail for a query, THE Worker_Scheduler SHALL call the Serper API as fallback
2. THE Worker_Scheduler SHALL track fallback usage and emit metrics
3. WHEN Serper fallback is used, THE Worker_Scheduler SHALL cache the result normally
4. THE Admin_Service SHALL allow configuring fallback thresholds and circuit breakers
5. IF Serper API is unavailable, THEN THE Worker_Scheduler SHALL return a service unavailable error with retry guidance

### Requirement 11: Provider Abstraction

**User Story:** As a system operator, I want the proxy pool to be provider-agnostic, so that we can add or switch proxy providers without code changes.

#### Acceptance Criteria

1. THE Scraper_Pool SHALL define a common interface for proxy providers
2. WHEN a new proxy provider is added, THE Scraper_Pool SHALL integrate it through configuration only
3. THE Scraper_Pool SHALL support mixing proxies from multiple providers in the same pool
4. THE Scraper_Pool SHALL track health and performance metrics per provider
5. WHEN a provider's proxies consistently fail, THE Scraper_Pool SHALL reduce their selection weight
