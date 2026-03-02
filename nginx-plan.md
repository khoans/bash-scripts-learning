# Nginx Practice - Implementation Plan

> **Target audience:** Java/Spring Boot developer (2 years experience) with basic Docker knowledge.
> **Goal:** Master Nginx as a reverse proxy, load balancer, and web server for Spring Boot applications.

---

## Prerequisites

| Tool | Purpose |
|------|---------|
| Docker Desktop | Run Nginx and Spring Boot apps in containers |
| Docker Compose | Orchestrate multi-container setups |
| WSL2 (Ubuntu) or Linux VM | Native Nginx installation practice |
| A Spring Boot app with REST endpoints | Backend to proxy to |
| `curl` and a browser | Testing |
| VS Code + Nginx config extension | Syntax highlighting |

> **Setup:** We will use Docker for most exercises to keep things portable and repeatable. Some exercises will also cover bare-metal installation on WSL2/Ubuntu.

---

## Phase 1: Nginx Fundamentals (Week 1-2)

### 1.1 — Installation & First Run

**Goal:** Install Nginx and serve a static page.

**Option A: Docker (recommended for getting started)**

```bash
# Run Nginx with default config
docker run -d --name my-nginx -p 8080:80 nginx:latest

# Verify it works
curl http://localhost:8080

# View the default config
docker exec my-nginx cat /etc/nginx/nginx.conf
docker exec my-nginx cat /etc/nginx/conf.d/default.conf

# Stop and clean up
docker stop my-nginx && docker rm my-nginx
```

**Option B: WSL2/Ubuntu native install**

```bash
# Install
sudo apt update && sudo apt install -y nginx

# Start and enable
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx

# Verify
curl http://localhost
```

**Exercises:**
1. Run Nginx in Docker and access the default welcome page.
2. Install Nginx natively on WSL2 and verify it starts on boot.
3. Explore the default configuration files — identify the key directives.

---

### 1.2 — Understanding Nginx Configuration Structure

**Goal:** Learn the config hierarchy and core directives.

```nginx
# /etc/nginx/nginx.conf — Main configuration file

# Main context (global settings)
user  nginx;
worker_processes  auto;              # Number of worker processes (match CPU cores)
error_log  /var/log/nginx/error.log warn;
pid        /var/run/nginx.pid;

# Events context (connection handling)
events {
    worker_connections  1024;        # Max connections per worker
    multi_accept        on;          # Accept multiple connections at once
}

# HTTP context (web server settings)
http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    # Logging format
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile        on;              # Efficient file serving
    tcp_nopush      on;              # Optimize packet sending
    keepalive_timeout  65;           # Keep connections alive

    # Include server blocks from conf.d/
    include /etc/nginx/conf.d/*.conf;
}
```

**Key concepts:**
- **Main context** → global process settings
- **Events block** → connection handling
- **HTTP block** → web server configuration
- **Server block** → virtual host (like Apache VirtualHost)
- **Location block** → URL path matching rules

**Config hierarchy:**
```
nginx.conf
├── events { }
└── http { }
    ├── server { }        (virtual host)
    │   ├── location / { }
    │   ├── location /api { }
    │   └── location /static { }
    └── server { }        (another virtual host)
```

**Exercises:**
1. Read and annotate every line of the default `nginx.conf`.
2. Identify the context levels: main → events → http → server → location.
3. Understand the `include` directive and how `conf.d/*.conf` works.

---

### 1.3 — Serving Static Files

**Goal:** Configure Nginx to serve a static website.

**Project structure:**
```
nginx-practice/
├── docker-compose.yml
├── nginx/
│   └── conf.d/
│       └── static-site.conf
└── static/
    ├── index.html
    ├── css/
    │   └── style.css
    ├── js/
    │   └── app.js
    └── images/
        └── logo.png
```

**static-site.conf:**
```nginx
server {
    listen       80;
    server_name  localhost;

    # Root directory for static files
    root   /usr/share/nginx/html;
    index  index.html;

    # Serve static files directly
    location / {
        try_files $uri $uri/ =404;
    }

    # Cache static assets
    location ~* \.(css|js|png|jpg|jpeg|gif|ico|svg)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # Custom error pages
    error_page  404  /404.html;
    error_page  500 502 503 504  /50x.html;
}
```

**docker-compose.yml:**
```yaml
version: "3.8"
services:
  nginx:
    image: nginx:latest
    ports:
      - "8080:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d
      - ./static:/usr/share/nginx/html
```

**Exercises:**
1. Create a simple HTML page and serve it with Nginx.
2. Add CSS/JS assets and configure caching headers.
3. Set up custom 404 and 500 error pages.
4. Use `curl -I` to inspect response headers.

---

### 1.4 — Logging & Debugging

**Goal:** Understand and customize Nginx logging.

```nginx
http {
    # Custom log format with request timing
    log_format detailed '$remote_addr - $remote_user [$time_local] '
                        '"$request" $status $body_bytes_sent '
                        '"$http_referer" "$http_user_agent" '
                        'rt=$request_time urt=$upstream_response_time';

    # JSON log format (for log aggregation tools)
    log_format json_logs escape=json
        '{'
            '"time": "$time_iso8601",'
            '"remote_addr": "$remote_addr",'
            '"request": "$request",'
            '"status": $status,'
            '"body_bytes_sent": $body_bytes_sent,'
            '"request_time": $request_time,'
            '"upstream_response_time": "$upstream_response_time",'
            '"http_user_agent": "$http_user_agent"'
        '}';

    access_log /var/log/nginx/access.log detailed;
}
```

**Useful commands:**
```bash
# Test configuration syntax
nginx -t

# Reload without downtime
nginx -s reload

# View logs in real time
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log

# Debug log level (very verbose — use temporarily)
error_log /var/log/nginx/error.log debug;
```

**Exercises:**
1. Create a custom log format that includes response time.
2. Set up JSON logging for structured log analysis.
3. Intentionally break the config and practice `nginx -t` debugging.
4. Use `tail -f` to watch access logs as you make requests.

---

## Phase 2: Reverse Proxy for Spring Boot (Week 3-4)

### 2.1 — Basic Reverse Proxy

**Goal:** Put Nginx in front of a Spring Boot application.

**Architecture:**
```
Client → Nginx (:80) → Spring Boot (:8080)
```

**docker-compose.yml:**
```yaml
version: "3.8"
services:
  nginx:
    image: nginx:latest
    ports:
      - "80:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d
    depends_on:
      - spring-app

  spring-app:
    build: ./spring-app
    expose:
      - "8080"
    environment:
      - SPRING_PROFILES_ACTIVE=docker
```

**reverse-proxy.conf:**
```nginx
upstream spring_backend {
    server spring-app:8080;
}

server {
    listen 80;
    server_name localhost;

    # Proxy all requests to Spring Boot
    location / {
        proxy_pass http://spring_backend;

        # Forward original client information
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Timeouts
        proxy_connect_timeout  60s;
        proxy_send_timeout     60s;
        proxy_read_timeout     60s;
    }
}
```

**Spring Boot configuration (`application.properties`):**
```properties
# Trust Nginx proxy headers
server.forward-headers-strategy=native
server.tomcat.remoteip.remote-ip-header=X-Real-IP
server.tomcat.remoteip.protocol-header=X-Forwarded-Proto
```

**Exercises:**
1. Set up Nginx as a reverse proxy for a Spring Boot app using Docker Compose.
2. Verify that `X-Forwarded-For` and `X-Real-IP` headers are passed correctly.
3. Test with `curl -v` to see all request/response headers.
4. Configure Spring Boot to trust the proxy headers.

---

### 2.2 — Path-Based Routing

**Goal:** Route different URL paths to different backend services.

```nginx
upstream user_service {
    server user-service:8081;
}

upstream order_service {
    server order-service:8082;
}

upstream payment_service {
    server payment-service:8083;
}

server {
    listen 80;
    server_name api.localhost;

    # API Gateway pattern — route by path
    location /api/users {
        proxy_pass http://user_service;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /api/orders {
        proxy_pass http://order_service;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /api/payments {
        proxy_pass http://payment_service;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # Serve frontend static files
    location / {
        root /usr/share/nginx/html;
        try_files $uri $uri/ /index.html;
    }
}
```

**Exercises:**
1. Create a Docker Compose setup with 3 Spring Boot microservices.
2. Configure Nginx to route `/api/users`, `/api/orders`, `/api/payments` to different services.
3. Serve a static frontend from Nginx while proxying API requests.
4. Test that each path correctly reaches the intended backend.

---

### 2.3 — Location Block Matching Rules

**Goal:** Understand Nginx location matching precedence.

```nginx
server {
    listen 80;

    # 1. Exact match (highest priority)
    location = /health {
        return 200 '{"status":"UP"}';
        add_header Content-Type application/json;
    }

    # 2. Preferential prefix match
    location ^~ /static/ {
        root /usr/share/nginx/html;
        expires 30d;
    }

    # 3. Regex match (case-sensitive)
    location ~ \.php$ {
        return 403;
    }

    # 4. Regex match (case-insensitive)
    location ~* \.(jpg|jpeg|png|gif|ico)$ {
        expires 365d;
        add_header Cache-Control "public, immutable";
    }

    # 5. Prefix match (lowest priority)
    location /api/ {
        proxy_pass http://spring_backend;
    }

    # 6. Default catch-all
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

**Matching priority (highest to lowest):**
1. `=`  — Exact match
2. `^~` — Preferential prefix (stops regex search)
3. `~`  — Regex, case-sensitive
4. `~*` — Regex, case-insensitive
5. *(none)* — Prefix match (longest wins)

**Exercises:**
1. Create a config with all location types and test which matches which URL.
2. Use `curl` to verify the matching behavior for edge cases.
3. Add an exact match for `/health` that returns a JSON health check response.

---

### 2.4 — WebSocket Proxying

**Goal:** Proxy WebSocket connections (for Spring Boot WebSocket/STOMP).

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;

    # WebSocket endpoint
    location /ws {
        proxy_pass http://spring_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;

        # Longer timeouts for WebSocket
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }

    # Regular HTTP
    location / {
        proxy_pass http://spring_backend;
        proxy_set_header Host $host;
    }
}
```

**Exercises:**
1. Add a WebSocket endpoint to your Spring Boot app.
2. Configure Nginx to proxy WebSocket connections.
3. Test with a WebSocket client (e.g., `wscat` or browser JavaScript).

---

## Phase 3: Server Blocks & Virtual Hosts (Week 5-6)

### 3.1 — Name-Based Virtual Hosts

**Goal:** Host multiple domains/apps on one Nginx instance.

```nginx
# app1.conf
server {
    listen 80;
    server_name app1.local;

    location / {
        proxy_pass http://app1-backend:8081;
        proxy_set_header Host $host;
    }
}

# app2.conf
server {
    listen 80;
    server_name app2.local;

    location / {
        proxy_pass http://app2-backend:8082;
        proxy_set_header Host $host;
    }
}

# Default server — catch unmatched requests
server {
    listen 80 default_server;
    server_name _;

    return 444;  # Close connection without response
}
```

**Local DNS setup (for testing):**
```bash
# Add to /etc/hosts (or C:\Windows\System32\drivers\etc\hosts on Windows)
127.0.0.1  app1.local
127.0.0.1  app2.local
```

**Exercises:**
1. Configure two server blocks for `app1.local` and `app2.local`.
2. Set up local DNS and test that each domain reaches the correct app.
3. Add a default server block that rejects unknown hostnames.
4. Use `curl -H "Host: app1.local" http://localhost` to test without DNS changes.

---

### 3.2 — SSL/TLS with Self-Signed Certificates

**Goal:** Enable HTTPS for your applications.

```bash
# Generate self-signed certificate for development
mkdir -p nginx/ssl

openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout nginx/ssl/server.key \
    -out nginx/ssl/server.crt \
    -subj "/CN=localhost/O=Dev/C=US"
```

```nginx
server {
    listen 80;
    server_name localhost;
    # Redirect all HTTP to HTTPS
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name localhost;

    # SSL certificate files
    ssl_certificate     /etc/nginx/ssl/server.crt;
    ssl_certificate_key /etc/nginx/ssl/server.key;

    # Modern SSL settings
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers         HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    ssl_session_cache   shared:SSL:10m;
    ssl_session_timeout 10m;

    # Security headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;

    location / {
        proxy_pass http://spring_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto https;
    }
}
```

**Exercises:**
1. Generate a self-signed certificate and configure HTTPS.
2. Set up HTTP → HTTPS redirect.
3. Add security headers (HSTS, X-Content-Type-Options, X-Frame-Options).
4. Use `curl -kv https://localhost` to verify the SSL handshake.
5. **Bonus:** Use Let's Encrypt with `certbot` for a real domain.

---

### 3.3 — SSL with Let's Encrypt (Production)

**Goal:** Automate free SSL certificates.

```nginx
# Initial config — HTTP only (for certificate issuance)
server {
    listen 80;
    server_name yourdomain.com;

    # Let's Encrypt challenge
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}
```

```bash
# Using certbot with Docker
docker run -it --rm \
    -v "/etc/letsencrypt:/etc/letsencrypt" \
    -v "/var/www/certbot:/var/www/certbot" \
    certbot/certbot certonly \
    --webroot -w /var/www/certbot \
    -d yourdomain.com

# Auto-renewal cron job
0 0 1 * * certbot renew --quiet && nginx -s reload
```

**Exercises:**
1. Set up the ACME challenge location block.
2. Use certbot to obtain a certificate (requires a real domain).
3. Automate renewal with a cron job.

---

## Phase 4: Load Balancing (Week 7-8)

### 4.1 — Basic Load Balancing

**Goal:** Distribute traffic across multiple Spring Boot instances.

```nginx
# Round-robin (default)
upstream spring_cluster {
    server spring-app-1:8080;
    server spring-app-2:8080;
    server spring-app-3:8080;
}

server {
    listen 80;

    location / {
        proxy_pass http://spring_cluster;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

**docker-compose.yml:**
```yaml
version: "3.8"
services:
  nginx:
    image: nginx:latest
    ports:
      - "80:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d
    depends_on:
      - spring-app-1
      - spring-app-2
      - spring-app-3

  spring-app-1:
    build: ./spring-app
    environment:
      - SERVER_PORT=8080
      - INSTANCE_ID=1

  spring-app-2:
    build: ./spring-app
    environment:
      - SERVER_PORT=8080
      - INSTANCE_ID=2

  spring-app-3:
    build: ./spring-app
    environment:
      - SERVER_PORT=8080
      - INSTANCE_ID=3
```

**Exercises:**
1. Deploy 3 instances of your Spring Boot app with Docker Compose.
2. Configure round-robin load balancing in Nginx.
3. Add an endpoint that returns the instance ID, then call it multiple times to see traffic distribution.

---

### 4.2 — Load Balancing Algorithms

**Goal:** Understand different distribution strategies.

```nginx
# 1. Round Robin (default) — equal distribution
upstream backend_rr {
    server app1:8080;
    server app2:8080;
    server app3:8080;
}

# 2. Weighted — more traffic to stronger servers
upstream backend_weighted {
    server app1:8080 weight=5;    # Gets 5x more traffic
    server app2:8080 weight=3;
    server app3:8080 weight=1;
}

# 3. Least Connections — route to least busy server
upstream backend_lc {
    least_conn;
    server app1:8080;
    server app2:8080;
    server app3:8080;
}

# 4. IP Hash — sticky sessions (same client → same server)
upstream backend_ip {
    ip_hash;
    server app1:8080;
    server app2:8080;
    server app3:8080;
}

# 5. Health checks & failover
upstream backend_ha {
    server app1:8080 max_fails=3 fail_timeout=30s;
    server app2:8080 max_fails=3 fail_timeout=30s;
    server app3:8080 backup;       # Only used when others are down
}
```

**Exercises:**
1. Test each algorithm and observe the traffic distribution.
2. Use weighted balancing — give one instance double the traffic and verify with logs.
3. Use `ip_hash` and verify the same client always hits the same backend.
4. Stop one backend and verify failover behavior.
5. Use the `backup` directive and confirm it only receives traffic during failures.

---

### 4.3 — Health Checks & Graceful Degradation

**Goal:** Handle backend failures without dropping requests.

```nginx
upstream spring_cluster {
    server app1:8080 max_fails=3 fail_timeout=30s;
    server app2:8080 max_fails=3 fail_timeout=30s;
    server app3:8080 max_fails=3 fail_timeout=30s;
}

server {
    listen 80;

    location / {
        proxy_pass http://spring_cluster;

        # Retry on failure — try next upstream server
        proxy_next_upstream error timeout http_502 http_503 http_504;
        proxy_next_upstream_tries 3;
        proxy_next_upstream_timeout 10s;

        proxy_connect_timeout 5s;
        proxy_read_timeout 30s;
    }

    # Custom error page when all backends are down
    error_page 502 503 504 /maintenance.html;
    location = /maintenance.html {
        root /usr/share/nginx/html;
        internal;
    }
}
```

**Exercises:**
1. Configure `max_fails` and `fail_timeout` and test by stopping backends.
2. Use `proxy_next_upstream` to retry failed requests on the next server.
3. Create a maintenance page that appears when all backends are down.
4. Write a bash script that monitors the Nginx upstream status.

---

## Phase 5: Performance Optimization (Week 9-10)

### 5.1 — Caching

**Goal:** Cache backend responses to reduce load on Spring Boot.

```nginx
# Define cache zone
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=spring_cache:10m
                 max_size=1g inactive=60m use_temp_path=off;

server {
    listen 80;

    # Cache API responses
    location /api/ {
        proxy_pass http://spring_backend;

        proxy_cache spring_cache;
        proxy_cache_valid 200 10m;          # Cache 200 responses for 10 min
        proxy_cache_valid 404 1m;           # Cache 404 for 1 min
        proxy_cache_key "$request_uri";
        proxy_cache_use_stale error timeout updating http_500 http_502 http_503;

        # Add cache status header for debugging
        add_header X-Cache-Status $upstream_cache_status;
    }

    # Don't cache POST/PUT/DELETE
    location /api/ {
        if ($request_method !~ ^(GET|HEAD)$) {
            set $no_cache 1;
        }
        proxy_no_cache $no_cache;
        proxy_cache_bypass $no_cache;
    }

    # Bypass cache with query parameter: ?nocache=1
    location /api/ {
        proxy_cache_bypass $arg_nocache;
    }
}
```

**Exercises:**
1. Set up proxy caching for GET requests to your Spring Boot API.
2. Add `X-Cache-Status` header and verify HIT/MISS/BYPASS responses.
3. Configure cache invalidation rules.
4. Test cache performance with `ab` (Apache Bench) or `wrk`.

---

### 5.2 — Gzip Compression

**Goal:** Reduce bandwidth by compressing responses.

```nginx
http {
    # Enable gzip compression
    gzip on;
    gzip_vary on;                    # Add Vary: Accept-Encoding header
    gzip_min_length 1000;            # Don't compress tiny responses
    gzip_comp_level 6;               # Compression level (1-9, 6 is balanced)
    gzip_proxied any;                # Compress proxied responses too

    # MIME types to compress
    gzip_types
        text/plain
        text/css
        text/javascript
        application/javascript
        application/json
        application/xml
        application/xml+rss
        image/svg+xml;
}
```

**Exercises:**
1. Enable gzip and verify compression with `curl -H "Accept-Encoding: gzip" -v`.
2. Compare response sizes with and without compression.
3. Test with different `gzip_comp_level` values and measure CPU vs size trade-off.

---

### 5.3 — Connection & Buffer Tuning

**Goal:** Optimize Nginx for high traffic.

```nginx
# Worker process tuning
worker_processes auto;          # One worker per CPU core
worker_rlimit_nofile 65535;     # Max open files per worker

events {
    worker_connections 4096;    # Max connections per worker
    multi_accept on;            # Accept multiple connections at once
    use epoll;                  # Efficient event model (Linux)
}

http {
    # Keep-alive connections
    keepalive_timeout 65;
    keepalive_requests 100;

    # Upstream keep-alive (reuse connections to Spring Boot)
    upstream spring_backend {
        server app:8080;
        keepalive 32;           # Pool of persistent connections
    }

    server {
        location / {
            proxy_pass http://spring_backend;
            proxy_http_version 1.1;
            proxy_set_header Connection "";  # Required for upstream keepalive
        }
    }

    # Buffer tuning
    client_body_buffer_size     16k;
    client_max_body_size        10m;     # Max upload size
    proxy_buffer_size           4k;
    proxy_buffers               8 16k;
    proxy_busy_buffers_size     32k;

    # Timeouts
    client_body_timeout   12s;
    client_header_timeout 12s;
    send_timeout          10s;
}
```

**Exercises:**
1. Tune `worker_processes` and `worker_connections` for your system.
2. Enable upstream keep-alive and measure connection reuse.
3. Adjust buffer sizes for your API's typical response sizes.
4. Load test with `wrk` before and after tuning.

---

### 5.4 — Rate Limiting & Security

**Goal:** Protect your backend from abuse.

```nginx
http {
    # Define rate limit zones
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;
    limit_req_zone $binary_remote_addr zone=login_limit:10m rate=1r/s;
    limit_conn_zone $binary_remote_addr zone=conn_limit:10m;

    server {
        # General API rate limit: 10 requests/sec, burst up to 20
        location /api/ {
            limit_req zone=api_limit burst=20 nodelay;
            proxy_pass http://spring_backend;
        }

        # Strict rate limit on login: 1 request/sec
        location /api/auth/login {
            limit_req zone=login_limit burst=5;
            proxy_pass http://spring_backend;
        }

        # Connection limit: max 10 concurrent connections per IP
        location / {
            limit_conn conn_limit 10;
            proxy_pass http://spring_backend;
        }

        # Block bad user agents
        if ($http_user_agent ~* (bot|crawl|spider|scan)) {
            return 403;
        }

        # Block access to sensitive paths
        location ~ /\. {
            deny all;
        }

        location ~ ^/(admin|actuator) {
            allow 10.0.0.0/8;       # Allow internal network
            deny all;                # Deny everyone else
        }
    }
}
```

**Exercises:**
1. Add rate limiting to your API endpoints.
2. Test rate limiting with rapid `curl` calls or `ab`.
3. Restrict access to Spring Boot Actuator endpoints by IP.
4. Block common attack patterns with location rules.

---

## Phase 6: Advanced Scenarios (Week 11-12)

### 6.1 — Nginx as an API Gateway

**Goal:** Build a full API gateway with Nginx.

```nginx
# Rate limiting
limit_req_zone $binary_remote_addr zone=api:10m rate=100r/s;

# Cache
proxy_cache_path /var/cache/nginx/api levels=1:2 keys_zone=api_cache:10m max_size=1g;

# CORS headers map
map $http_origin $cors_origin {
    default "";
    "~^https?://localhost(:[0-9]+)?$" "$http_origin";
    "~^https://.*\.yourdomain\.com$" "$http_origin";
}

upstream user_service    { server user-svc:8080;    keepalive 16; }
upstream order_service   { server order-svc:8080;   keepalive 16; }
upstream product_service { server product-svc:8080; keepalive 16; }

server {
    listen 443 ssl;
    server_name api.yourdomain.com;

    ssl_certificate     /etc/nginx/ssl/cert.pem;
    ssl_certificate_key /etc/nginx/ssl/key.pem;

    # Global rate limit
    limit_req zone=api burst=50 nodelay;

    # CORS headers
    add_header Access-Control-Allow-Origin $cors_origin always;
    add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS" always;
    add_header Access-Control-Allow-Headers "Authorization, Content-Type" always;

    # Handle CORS preflight
    if ($request_method = OPTIONS) {
        return 204;
    }

    # Service routing
    location /api/v1/users {
        proxy_pass http://user_service;
        include /etc/nginx/proxy_params;
    }

    location /api/v1/orders {
        proxy_pass http://order_service;
        include /etc/nginx/proxy_params;
    }

    location /api/v1/products {
        proxy_pass http://product_service;
        proxy_cache api_cache;
        proxy_cache_valid 200 5m;
        add_header X-Cache-Status $upstream_cache_status;
        include /etc/nginx/proxy_params;
    }

    # Health endpoint
    location = /health {
        access_log off;
        return 200 '{"status":"UP"}';
        add_header Content-Type application/json;
    }
}
```

**proxy_params (reusable include):**
```nginx
proxy_http_version 1.1;
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_set_header Connection "";
proxy_connect_timeout 5s;
proxy_read_timeout 30s;
proxy_next_upstream error timeout http_502 http_503;
```

**Exercises:**
1. Build a complete API gateway with routing, CORS, rate limiting, and caching.
2. Add request/response logging for each service.
3. Implement API versioning (`/api/v1/` vs `/api/v2/`).
4. Add authentication pass-through to a JWT validation service.

---

### 6.2 — Blue-Green & Canary Deployments

**Goal:** Zero-downtime deployments with Nginx.

```nginx
# Blue-Green deployment
upstream blue {
    server app-blue:8080;
}

upstream green {
    server app-green:8080;
}

# Switch between blue and green by changing this map
map $cookie_canary $backend {
    default "blue";
    "green" "green";
}

server {
    listen 80;

    location / {
        # Simple blue/green: change this line to switch
        proxy_pass http://blue;

        # OR canary: route 10% to green
        # split_clients "${remote_addr}" $variant {
        #     10%  green;
        #     *    blue;
        # }
        # proxy_pass http://$variant;
    }
}
```

**Exercises:**
1. Set up blue-green deployment with two backend versions.
2. Write a bash script that switches traffic from blue to green.
3. Implement canary deployment: route 10% of traffic to the new version.
4. Add a health check that automatically rolls back if the new version fails.

---

### 6.3 — Nginx with Docker Compose — Full Stack

**Goal:** Build a production-like Docker Compose setup.

```yaml
version: "3.8"

services:
  nginx:
    image: nginx:latest
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./nginx/ssl:/etc/nginx/ssl:ro
      - ./static:/usr/share/nginx/html:ro
      - nginx-cache:/var/cache/nginx
    depends_on:
      - spring-app
    restart: unless-stopped
    networks:
      - frontend
      - backend

  spring-app:
    build:
      context: ./spring-app
      dockerfile: Dockerfile
    expose:
      - "8080"
    environment:
      - SPRING_PROFILES_ACTIVE=docker
      - SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/myapp
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - backend

  db:
    image: postgres:15
    environment:
      - POSTGRES_DB=myapp
      - POSTGRES_USER=app
      - POSTGRES_PASSWORD_FILE=/run/secrets/db_password
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d myapp"]
      interval: 10s
      timeout: 5s
      retries: 5
    secrets:
      - db_password
    networks:
      - backend

volumes:
  pgdata:
  nginx-cache:

networks:
  frontend:
  backend:

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

**Exercises:**
1. Build the full stack: Nginx + Spring Boot + PostgreSQL.
2. Configure network isolation (frontend/backend).
3. Add health checks for all services.
4. Use Docker secrets for sensitive configuration.
5. Write a bash script to manage the entire stack (start/stop/logs/rebuild).

---

## Phase 7: Capstone Project (Week 13-14)

### Production-Ready Microservices Platform

Build a complete platform with:

```
                    ┌─────────────┐
                    │   Client    │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │   Nginx     │
                    │  (Gateway)  │
                    │ SSL + Cache │
                    │ Rate Limit  │
                    └──────┬──────┘
                           │
            ┌──────────────┼──────────────┐
            │              │              │
     ┌──────▼──────┐ ┌────▼─────┐ ┌──────▼──────┐
     │ User Service│ │Order Svc │ │Product Svc  │
     │ (x2 replicas)│ │(x2)     │ │(x2)         │
     └──────┬──────┘ └────┬─────┘ └──────┬──────┘
            │              │              │
            └──────────────┼──────────────┘
                           │
                    ┌──────▼──────┐
                    │ PostgreSQL  │
                    └─────────────┘
```

**Requirements:**

1. **Nginx** as the API gateway with:
   - SSL termination (self-signed for dev, Let's Encrypt for prod)
   - Path-based routing to microservices
   - Load balancing with health checks
   - Response caching for GET requests
   - Rate limiting per endpoint
   - CORS configuration
   - Gzip compression
   - Custom access logging (JSON format)
   - Security headers

2. **Multiple Spring Boot services** (at least 2) with:
   - REST APIs
   - Actuator health endpoints
   - Multiple replicas for load balancing

3. **Infrastructure:**
   - Docker Compose for the entire stack
   - Network isolation (public/private)
   - Health checks for all services
   - Centralized logging

4. **Bash automation scripts:**
   - `deploy.sh` — Build and deploy the entire platform
   - `scale.sh` — Scale services up/down
   - `health.sh` — Check health of all services
   - `logs.sh` — Aggregate and search logs
   - `rollback.sh` — Rollback to previous version

---

## Recommended Resources

| Resource | Link |
|----------|------|
| Nginx Official Docs | https://nginx.org/en/docs/ |
| Nginx Beginner's Guide | https://nginx.org/en/docs/beginners_guide.html |
| Digital Ocean Nginx Guides | https://www.digitalocean.com/community/tags/nginx |
| Nginx Config Generator | https://www.digitalocean.com/community/tools/nginx |
| Mozilla SSL Config Generator | https://ssl-config.mozilla.org/ |
| Nginx Admin's Handbook | https://github.com/trimstray/nginx-admins-handbook |

---

## Tips for Java Developers

1. **Nginx is your front door** — It handles SSL, caching, compression, and security so your Spring Boot app doesn't have to.
2. **Think of `upstream` like a service registry** — Similar to Eureka/Consul but static.
3. **Location blocks are like `@RequestMapping`** — They route URLs to handlers.
4. **`proxy_pass` is the core** — Most of your work is configuring how requests are proxied.
5. **Always use `nginx -t`** — Test your config before reloading, just like compiling before deploying.
6. **Docker Compose is your best friend** — It lets you simulate production architecture locally.
7. **Log everything** — Use the `X-Cache-Status`, `X-Request-ID`, and custom headers to debug issues.
