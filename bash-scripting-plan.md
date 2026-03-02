# Bash Scripting Practice - Implementation Plan

> **Target audience:** Java/Spring Boot developer (2 years experience) with basic Docker knowledge.
> **Goal:** Automate development workflow tasks — building, deploying, managing files, and scheduling.

---

## Prerequisites

| Tool | Purpose |
|------|---------|
| Git Bash or WSL2 (Ubuntu) | Bash environment on Windows |
| VS Code + Bash IDE extension | Editor with syntax highlighting & linting |
| Docker Desktop | Container-based exercises |
| A sample Spring Boot project | Real-world practice target |
| ShellCheck (`apt install shellcheck`) | Static analysis for bash scripts |

> **Recommendation:** Use **WSL2 with Ubuntu** for a full Linux experience. All exercises below assume a Linux-like environment.

---

## Phase 1: Foundations (Week 1-2)

### 1.1 — Hello World & Script Structure

**Goal:** Understand shebang, permissions, and basic execution.

```bash
#!/usr/bin/env bash
# hello.sh — your first script
set -euo pipefail  # strict mode: exit on error, undefined vars, pipe failures

echo "Hello, $(whoami)! Today is $(date +%Y-%m-%d)"
```

**Exercises:**
1. Create `hello.sh`, make it executable (`chmod +x hello.sh`), and run it.
2. Experiment with removing the shebang — what happens?
3. Add `set -euo pipefail` and intentionally reference an undefined variable to see it fail.

**Key concepts:**
- `#!/usr/bin/env bash` vs `#!/bin/bash`
- `chmod +x` and file permissions (`rwx`)
- `set -euo pipefail` — always use this in scripts

---

### 1.2 — Variables, Data Types & Quoting

**Goal:** Master variables, string manipulation, and quoting rules.

```bash
#!/usr/bin/env bash
set -euo pipefail

APP_NAME="my-spring-app"
VERSION="1.0.0"
JAR_FILE="${APP_NAME}-${VERSION}.jar"

echo "Building ${JAR_FILE}..."
echo "Characters in name: ${#APP_NAME}"
echo "Uppercase: ${APP_NAME^^}"
echo "Replace 'spring' with 'boot': ${APP_NAME/spring/boot}"
```

**Exercises:**
1. Create variables for your project name, version, and environment (dev/staging/prod).
2. Practice string operations: `${var:-default}`, `${var:?error}`, `${var%pattern}`, `${var##pattern}`.
3. Understand the difference between `"double"`, `'single'`, and `` `backticks` `` quoting.

---

### 1.3 — Input, Arguments & Exit Codes

**Goal:** Handle user input and command-line arguments.

```bash
#!/usr/bin/env bash
set -euo pipefail

# Positional arguments
SCRIPT_NAME="$0"
ENVIRONMENT="${1:?Usage: $0 <environment>}"
PROFILE="${2:-default}"

echo "Deploying to ${ENVIRONMENT} with profile ${PROFILE}"

# Exit codes
if [[ "${ENVIRONMENT}" == "production" ]]; then
    echo "WARNING: Production deployment!"
    exit 1
fi
```

**Exercises:**
1. Write a script that takes a project name and version as arguments.
2. Use `$#` to validate the number of arguments.
3. Use `read -p` for interactive input with a prompt.
4. Practice exit codes: `0` = success, `1` = general error, `2` = misuse.

---

### 1.4 — Conditionals & Test Operators

**Goal:** Make decisions in scripts.

```bash
#!/usr/bin/env bash
set -euo pipefail

JAR_FILE="target/app.jar"

# File tests
if [[ -f "${JAR_FILE}" ]]; then
    echo "JAR exists, size: $(stat -c%s "${JAR_FILE}") bytes"
elif [[ -d "target" ]]; then
    echo "Target dir exists but JAR not found — run mvn package first"
else
    echo "No target directory — run mvn clean package"
fi

# String comparison
ENV="${1:-dev}"
if [[ "${ENV}" == "prod" || "${ENV}" == "production" ]]; then
    echo "Production mode"
fi

# Numeric comparison
DISK_USAGE=$(df / --output=pcent | tail -1 | tr -d '% ')
if (( DISK_USAGE > 80 )); then
    echo "WARNING: Disk usage at ${DISK_USAGE}%"
fi
```

**Exercises:**
1. Write a script that checks if `mvn` / `java` / `docker` are installed.
2. Check if a `.jar` file exists before attempting to run it.
3. Compare Java versions and warn if below a minimum version.

---

### 1.5 — Loops

**Goal:** Iterate over files, lists, and command output.

```bash
#!/usr/bin/env bash
set -euo pipefail

# For loop — iterate over environments
for env in dev staging prod; do
    echo "Generating config for: ${env}"
done

# While loop — read file line by line
while IFS= read -r line; do
    echo "Processing: ${line}"
done < "servers.txt"

# C-style for loop
for (( i=1; i<=5; i++ )); do
    echo "Attempt ${i} of 5..."
done

# Loop over files
for file in src/main/resources/*.properties; do
    echo "Config file: ${file}"
done
```

**Exercises:**
1. Loop over all `.java` files in `src/` and count lines of code.
2. Read a list of server hostnames from a file and ping each one.
3. Implement a retry loop that attempts a command up to 3 times with a delay.

---

## Phase 2: Working with Files & Text Processing (Week 3-4)

### 2.1 — File & Directory Operations

**Goal:** Automate file management tasks.

```bash
#!/usr/bin/env bash
set -euo pipefail

PROJECT_DIR="my-spring-app"
BACKUP_DIR="backups/$(date +%Y%m%d)"

# Create directory structure
mkdir -p "${BACKUP_DIR}"
mkdir -p "${PROJECT_DIR}"/{src/main/java,src/main/resources,src/test/java}

# Copy with preservation
cp -rp "config/" "${BACKUP_DIR}/"

# Find and clean
find "target/" -name "*.class" -type f -delete
find "/tmp" -name "*.log" -mtime +7 -delete

# Safe move with backup
mv --backup=numbered "app.conf" "app.conf.bak"
```

**Exercises:**
1. Write a script that creates a standard Maven project directory structure.
2. Create a cleanup script that removes `.class`, `.log`, and `target/` directories.
3. Write a backup script that archives `src/` and `resources/` with a timestamp.

---

### 2.2 — Text Processing (grep, sed, awk, cut, sort)

**Goal:** Extract and transform data from files and command output.

```bash
#!/usr/bin/env bash
set -euo pipefail

LOG_FILE="application.log"

# grep — find patterns
grep -c "ERROR" "${LOG_FILE}"                    # count errors
grep -n "Exception" "${LOG_FILE}" | tail -20     # last 20 exceptions with line numbers
grep -rn "TODO" src/ --include="*.java"          # find TODOs in source

# sed — stream editing
sed -i 's/localhost:8080/api.example.com/g' "application.properties"
sed -n '10,20p' "${LOG_FILE}"                    # print lines 10-20

# awk — column processing
awk '/ERROR/ {print $1, $2, $NF}' "${LOG_FILE}"  # date, time, message for errors
docker ps --format '{{.Names}}\t{{.Status}}' | awk '{print $1, $2}'

# Combine: find top 10 most frequent error messages
grep "ERROR" "${LOG_FILE}" | awk -F'] ' '{print $NF}' | sort | uniq -c | sort -rn | head -10
```

**Exercises:**
1. Parse a Spring Boot log and extract: error count by hour, top exceptions, slow requests.
2. Use `sed` to update `application.properties` values from a script.
3. Use `awk` to parse `mvn dependency:tree` output and list all dependencies.
4. Write a script that searches Java files for `System.out.println` and reports them.

---

### 2.3 — Pipes, Redirection & Process Substitution

**Goal:** Chain commands and control I/O.

```bash
#!/usr/bin/env bash
set -euo pipefail

# Redirect stdout and stderr separately
mvn clean package > build.log 2> build-errors.log

# Redirect both to same file
mvn clean package &> build-all.log

# Tee — write to file AND stdout
mvn clean package 2>&1 | tee build.log

# Process substitution — compare two command outputs
diff <(git log --oneline main) <(git log --oneline develop)

# Here document for multi-line input
cat > application.properties << 'EOF'
server.port=8080
spring.profiles.active=dev
logging.level.root=INFO
EOF
```

**Exercises:**
1. Redirect build output to a timestamped log file.
2. Create a pipeline that finds the largest files in your project.
3. Use `tee` to log a deployment process while showing live output.

---

## Phase 3: Functions & Script Organization (Week 5-6)

### 3.1 — Functions

**Goal:** Write reusable, modular functions.

```bash
#!/usr/bin/env bash
set -euo pipefail

# Logging function
log() {
    local level="$1"
    shift
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [${level}] $*"
}

# Function with return value
check_java_version() {
    local required_version="${1:?Required version not specified}"
    local current_version
    current_version=$(java -version 2>&1 | head -1 | awk -F'"' '{print $2}' | cut -d'.' -f1)

    if (( current_version < required_version )); then
        log "ERROR" "Java ${required_version}+ required, found ${current_version}"
        return 1
    fi
    log "INFO" "Java version ${current_version} OK"
    return 0
}

# Usage
if check_java_version 17; then
    log "INFO" "Proceeding with build..."
fi
```

**Exercises:**
1. Write a `die()` function that prints an error and exits.
2. Create a `retry()` function that retries a command N times with backoff.
3. Build a `require_command()` function that checks if a tool is installed.

---

### 3.2 — Script Organization & Sourcing

**Goal:** Build a reusable library of functions.

```
project/
├── scripts/
│   ├── lib/
│   │   ├── common.sh       # Logging, error handling, utilities
│   │   ├── docker.sh       # Docker helper functions
│   │   └── maven.sh        # Maven build helpers
│   ├── build.sh            # Build script
│   ├── deploy.sh           # Deployment script
│   └── setup.sh            # Environment setup
```

```bash
#!/usr/bin/env bash
# build.sh
set -euo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
source "${SCRIPT_DIR}/lib/common.sh"
source "${SCRIPT_DIR}/lib/maven.sh"

main() {
    log "INFO" "Starting build..."
    check_prerequisites
    run_maven_build
    log "INFO" "Build complete"
}

main "$@"
```

**Exercises:**
1. Create a `lib/common.sh` with logging, error handling, and utility functions.
2. Build a `build.sh` that sources the library and orchestrates a Maven build.
3. Add argument parsing with `getopts` or a `while/case` pattern.

---

### 3.3 — Error Handling & Traps

**Goal:** Write robust scripts that handle failures gracefully.

```bash
#!/usr/bin/env bash
set -euo pipefail

TEMP_DIR=""

cleanup() {
    local exit_code=$?
    if [[ -n "${TEMP_DIR}" && -d "${TEMP_DIR}" ]]; then
        rm -rf "${TEMP_DIR}"
        echo "Cleaned up temp directory"
    fi
    exit "${exit_code}"
}

trap cleanup EXIT
trap 'echo "Script interrupted"; exit 130' INT TERM

main() {
    TEMP_DIR="$(mktemp -d)"
    echo "Working in ${TEMP_DIR}"

    # Simulated work that might fail
    cp important-file.txt "${TEMP_DIR}/"
    process_file "${TEMP_DIR}/important-file.txt"
}

main "$@"
```

**Exercises:**
1. Write a deploy script with a `trap` that rolls back on failure.
2. Implement a lock file mechanism to prevent concurrent script execution.
3. Add signal handling for graceful shutdown of background processes.

---

## Phase 4: Real-World Automation (Week 7-8)

### 4.1 — Maven/Gradle Build Automation

**Goal:** Automate your Java build pipeline.

```bash
#!/usr/bin/env bash
set -euo pipefail

# Smart build script
build() {
    local skip_tests="${SKIP_TESTS:-false}"
    local profile="${SPRING_PROFILE:-dev}"

    log "INFO" "Building with profile: ${profile}"

    local mvn_args=("clean" "package")
    if [[ "${skip_tests}" == "true" ]]; then
        mvn_args+=("-DskipTests")
    fi
    mvn_args+=("-P${profile}")

    mvn "${mvn_args[@]}" 2>&1 | tee "build-$(date +%Y%m%d-%H%M%S).log"

    local jar_file
    jar_file=$(find target/ -name "*.jar" -not -name "*-sources.jar" | head -1)

    if [[ -z "${jar_file}" ]]; then
        log "ERROR" "No JAR file produced"
        return 1
    fi

    log "INFO" "Built: ${jar_file} ($(du -h "${jar_file}" | cut -f1))"
}
```

**Exercises:**
1. Write a full build script with: clean, compile, test, package stages.
2. Add version bumping (parse and update `pom.xml` version).
3. Create a multi-module build script that builds projects in dependency order.

---

### 4.2 — Docker Automation

**Goal:** Script Docker workflows for your Spring Boot apps.

```bash
#!/usr/bin/env bash
set -euo pipefail

APP_NAME="my-spring-app"
REGISTRY="registry.example.com"
VERSION="${1:?Usage: $0 <version>}"
IMAGE="${REGISTRY}/${APP_NAME}:${VERSION}"

docker_build() {
    log "INFO" "Building Docker image: ${IMAGE}"
    docker build \
        --build-arg JAR_FILE="target/${APP_NAME}-${VERSION}.jar" \
        --build-arg JAVA_VERSION=17 \
        --tag "${IMAGE}" \
        --tag "${REGISTRY}/${APP_NAME}:latest" \
        .
}

docker_push() {
    log "INFO" "Pushing to registry..."
    docker push "${IMAGE}"
    docker push "${REGISTRY}/${APP_NAME}:latest"
}

health_check() {
    local container_name="$1"
    local max_attempts=30

    for (( i=1; i<=max_attempts; i++ )); do
        if curl -sf "http://localhost:8080/actuator/health" > /dev/null 2>&1; then
            log "INFO" "Container is healthy"
            return 0
        fi
        log "INFO" "Waiting for container... (${i}/${max_attempts})"
        sleep 2
    done
    log "ERROR" "Container failed health check"
    return 1
}
```

**Exercises:**
1. Write a script that builds a Docker image for your Spring Boot app and tags it.
2. Create a `docker-compose` wrapper script that manages dev/staging/prod environments.
3. Implement a rolling deployment script: start new container, health check, stop old.

---

### 4.3 — Git Automation

**Goal:** Automate repetitive Git workflows.

```bash
#!/usr/bin/env bash
set -euo pipefail

# Auto-create a feature branch with Jira ticket prefix
create_feature_branch() {
    local ticket="$1"
    local description="$2"
    local branch="feature/${ticket}-$(echo "${description}" | tr ' ' '-' | tr '[:upper:]' '[:lower:]')"

    git checkout main
    git pull origin main
    git checkout -b "${branch}"
    echo "Created branch: ${branch}"
}

# Generate a changelog from git log
generate_changelog() {
    local from_tag="${1:-$(git describe --tags --abbrev=0)}"
    local to_ref="${2:-HEAD}"

    echo "## Changelog (${from_tag}..${to_ref})"
    echo ""
    git log "${from_tag}..${to_ref}" --pretty=format:"- %s (%an)" --no-merges
}
```

**Exercises:**
1. Write a pre-commit hook that runs `checkstyle` and rejects bad code.
2. Create a release script: bump version, update changelog, tag, push.
3. Build a script that generates a summary of changes between two branches.

---

### 4.4 — Log Analysis & Monitoring

**Goal:** Parse and analyze application logs.

```bash
#!/usr/bin/env bash
set -euo pipefail

LOG_FILE="${1:?Usage: $0 <log-file>}"

analyze_logs() {
    echo "=== Log Analysis: ${LOG_FILE} ==="
    echo ""

    echo "--- Error Summary ---"
    echo "Total lines:  $(wc -l < "${LOG_FILE}")"
    echo "ERROR count:  $(grep -c "ERROR" "${LOG_FILE}" || true)"
    echo "WARN count:   $(grep -c "WARN" "${LOG_FILE}" || true)"
    echo ""

    echo "--- Top 10 Exceptions ---"
    grep -oP '[\w.]+Exception' "${LOG_FILE}" | sort | uniq -c | sort -rn | head -10
    echo ""

    echo "--- Errors by Hour ---"
    grep "ERROR" "${LOG_FILE}" | awk '{print substr($2,1,2)":00"}' | sort | uniq -c | sort -rn
    echo ""

    echo "--- Slow Requests (>1000ms) ---"
    grep -P 'completed in \d{4,}ms' "${LOG_FILE}" | tail -10
}

analyze_logs
```

**Exercises:**
1. Write a real-time log monitor that highlights errors in red (`tput` colors).
2. Create a script that watches a log file and sends alerts on error patterns.
3. Build a log rotation script that compresses and archives old logs.

---

## Phase 5: Scheduling & System Administration (Week 9-10)

### 5.1 — Cron Jobs & Scheduling

**Goal:** Schedule scripts for automated execution.

```bash
# Crontab examples (edit with: crontab -e)

# Run backup every day at 2 AM
0 2 * * * /home/user/scripts/backup.sh >> /var/log/backup.log 2>&1

# Clean temp files every Sunday at midnight
0 0 * * 0 /home/user/scripts/cleanup.sh

# Health check every 5 minutes
*/5 * * * * /home/user/scripts/health-check.sh

# Monthly report on the 1st at 8 AM
0 8 1 * * /home/user/scripts/monthly-report.sh
```

```bash
#!/usr/bin/env bash
# health-check.sh — run periodically via cron
set -euo pipefail

ENDPOINTS=(
    "http://localhost:8080/actuator/health"
    "http://localhost:8081/actuator/health"
)
ALERT_EMAIL="dev-team@example.com"

for url in "${ENDPOINTS[@]}"; do
    status=$(curl -sf -o /dev/null -w "%{http_code}" "${url}" || echo "000")
    if [[ "${status}" != "200" ]]; then
        echo "ALERT: ${url} returned ${status}" | mail -s "Health Check Failed" "${ALERT_EMAIL}"
    fi
done
```

**Exercises:**
1. Set up a cron job that backs up your database daily.
2. Create a log rotation cron job.
3. Schedule a script that checks disk usage and sends an alert if above 80%.

---

### 5.2 — Process Management

**Goal:** Manage background processes and services.

```bash
#!/usr/bin/env bash
set -euo pipefail

PID_FILE="/var/run/myapp.pid"
JAR_FILE="target/app.jar"

start_app() {
    if [[ -f "${PID_FILE}" ]] && kill -0 "$(cat "${PID_FILE}")" 2>/dev/null; then
        echo "App is already running (PID: $(cat "${PID_FILE}"))"
        return 1
    fi

    java -jar "${JAR_FILE}" &
    echo $! > "${PID_FILE}"
    echo "Started app (PID: $(cat "${PID_FILE}"))"
}

stop_app() {
    if [[ ! -f "${PID_FILE}" ]]; then
        echo "PID file not found"
        return 1
    fi

    local pid
    pid=$(cat "${PID_FILE}")
    kill "${pid}"

    # Wait for graceful shutdown (max 30s)
    for (( i=0; i<30; i++ )); do
        if ! kill -0 "${pid}" 2>/dev/null; then
            rm -f "${PID_FILE}"
            echo "App stopped"
            return 0
        fi
        sleep 1
    done

    kill -9 "${pid}"
    rm -f "${PID_FILE}"
    echo "App force killed"
}

case "${1:-}" in
    start)  start_app ;;
    stop)   stop_app ;;
    restart) stop_app; start_app ;;
    status)
        if [[ -f "${PID_FILE}" ]] && kill -0 "$(cat "${PID_FILE}")" 2>/dev/null; then
            echo "Running (PID: $(cat "${PID_FILE}"))"
        else
            echo "Stopped"
        fi
        ;;
    *) echo "Usage: $0 {start|stop|restart|status}" ;;
esac
```

**Exercises:**
1. Write a service management script (start/stop/restart/status) for your Spring Boot app.
2. Create a watchdog script that restarts your app if it crashes.
3. Implement a script that manages multiple microservices simultaneously.

---

## Phase 6: Advanced Topics (Week 11-12)

### 6.1 — Arrays & Associative Arrays

```bash
#!/usr/bin/env bash
set -euo pipefail

# Indexed arrays
SERVICES=("user-service" "order-service" "payment-service")

for service in "${SERVICES[@]}"; do
    echo "Deploying: ${service}"
done

# Associative arrays (bash 4+)
declare -A SERVICE_PORTS
SERVICE_PORTS=(
    ["user-service"]=8081
    ["order-service"]=8082
    ["payment-service"]=8083
)

for service in "${!SERVICE_PORTS[@]}"; do
    port="${SERVICE_PORTS[${service}]}"
    echo "${service} -> port ${port}"
done
```

---

### 6.2 — Argument Parsing with getopts

```bash
#!/usr/bin/env bash
set -euo pipefail

usage() {
    cat << EOF
Usage: $(basename "$0") [OPTIONS] <command>

Options:
    -e, --env ENV        Target environment (dev|staging|prod)
    -v, --version VER    Application version
    -s, --skip-tests     Skip tests during build
    -h, --help           Show this help
EOF
}

ENV="dev"
VERSION=""
SKIP_TESTS=false

while [[ $# -gt 0 ]]; do
    case "$1" in
        -e|--env)      ENV="$2"; shift 2 ;;
        -v|--version)  VERSION="$2"; shift 2 ;;
        -s|--skip-tests) SKIP_TESTS=true; shift ;;
        -h|--help)     usage; exit 0 ;;
        --)            shift; break ;;
        -*)            echo "Unknown option: $1"; usage; exit 1 ;;
        *)             break ;;
    esac
done

COMMAND="${1:?No command specified. $(usage)}"
echo "Running '${COMMAND}' for env=${ENV}, version=${VERSION}, skip_tests=${SKIP_TESTS}"
```

---

### 6.3 — Parallel Execution & xargs

```bash
#!/usr/bin/env bash
set -euo pipefail

# Run tests for multiple modules in parallel
MODULES=("module-a" "module-b" "module-c")

for module in "${MODULES[@]}"; do
    (
        echo "Testing ${module}..."
        cd "${module}" && mvn test
        echo "${module}: DONE"
    ) &
done

wait
echo "All modules tested"

# xargs for parallel operations
find . -name "*.java" -print0 | xargs -0 -P4 -I{} sh -c 'wc -l "{}"' | sort -rn | head -20
```

---

### 6.4 — Interactive Menus & Terminal UI

```bash
#!/usr/bin/env bash
set -euo pipefail

# Colors
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'

print_header() {
    echo -e "${BLUE}================================${NC}"
    echo -e "${BLUE}  Spring Boot Dev Toolkit v1.0  ${NC}"
    echo -e "${BLUE}================================${NC}"
}

print_menu() {
    echo ""
    echo -e "${GREEN}1)${NC} Build project"
    echo -e "${GREEN}2)${NC} Run tests"
    echo -e "${GREEN}3)${NC} Start application"
    echo -e "${GREEN}4)${NC} Docker build & push"
    echo -e "${GREEN}5)${NC} Analyze logs"
    echo -e "${GREEN}6)${NC} Deploy"
    echo -e "${RED}0)${NC} Exit"
    echo ""
}

main() {
    print_header
    while true; do
        print_menu
        read -rp "Choose an option: " choice
        case "${choice}" in
            1) build_project ;;
            2) run_tests ;;
            3) start_app ;;
            4) docker_workflow ;;
            5) analyze_logs ;;
            6) deploy ;;
            0) echo "Bye!"; exit 0 ;;
            *) echo -e "${RED}Invalid option${NC}" ;;
        esac
    done
}
```

---

### 6.5 — Working with APIs (curl & jq)

```bash
#!/usr/bin/env bash
set -euo pipefail

API_BASE="http://localhost:8080/api"

# GET with jq parsing
get_users() {
    curl -sf "${API_BASE}/users" | jq '.[] | {id, name, email}'
}

# POST with JSON body
create_user() {
    local name="$1"
    local email="$2"

    curl -sf -X POST "${API_BASE}/users" \
        -H "Content-Type: application/json" \
        -d "{\"name\": \"${name}\", \"email\": \"${email}\"}" \
        | jq '.'
}

# Health check with response time
check_health() {
    local response
    response=$(curl -sf -w "\n%{http_code} %{time_total}" "${API_BASE}/actuator/health")

    local body http_code time_total
    body=$(echo "${response}" | head -n -1)
    http_code=$(echo "${response}" | tail -1 | awk '{print $1}')
    time_total=$(echo "${response}" | tail -1 | awk '{print $2}')

    echo "Status: ${http_code}, Time: ${time_total}s"
    echo "${body}" | jq '.'
}
```

**Exercises:**
1. Build a CLI tool that interacts with your Spring Boot REST API.
2. Create a smoke test script that hits all endpoints and validates responses.
3. Write an API load test script using parallel `curl` calls.

---

## Phase 7: Capstone Project (Week 13-14)

### Full CI/CD Pipeline in Bash

Build a complete deployment pipeline script that:

1. **Validates** the environment (Java, Maven, Docker installed).
2. **Builds** the Spring Boot application (Maven).
3. **Runs** unit and integration tests.
4. **Builds** a Docker image and tags it with the git commit SHA.
5. **Pushes** to a container registry.
6. **Deploys** to a target environment (using Docker Compose or SSH).
7. **Runs** health checks and smoke tests.
8. **Sends** notifications (Slack webhook or email) on success/failure.
9. **Rolls back** automatically if health checks fail.
10. **Logs** everything with timestamps to a file.

```
scripts/
├── pipeline.sh          # Main orchestrator
├── lib/
│   ├── common.sh        # Logging, error handling
│   ├── maven.sh         # Build functions
│   ├── docker.sh        # Docker functions
│   ├── deploy.sh        # Deployment functions
│   ├── notify.sh        # Notifications
│   └── healthcheck.sh   # Health check functions
├── config/
│   ├── dev.env
│   ├── staging.env
│   └── prod.env
└── tests/
    └── test-pipeline.sh # Tests for your scripts (using bats-core)
```

---

## Recommended Resources

| Resource | Link |
|----------|------|
| Bash Reference Manual | https://www.gnu.org/software/bash/manual/ |
| ShellCheck | https://www.shellcheck.net/ |
| Bash Pitfalls | https://mywiki.wooledge.org/BashPitfalls |
| BATS (Bash testing) | https://github.com/bats-core/bats-core |
| explainshell.com | https://explainshell.com/ |
| The Art of Command Line | https://github.com/jlevy/the-art-of-command-line |

---

## Tips for Java Developers

1. **Think in pipelines** — Bash is about composing small tools, similar to Java Streams.
2. **Always quote variables** — `"${var}"` prevents word splitting (like null safety).
3. **Use `set -euo pipefail`** — It's like enabling strict compiler warnings.
4. **ShellCheck is your linter** — Run it on every script, just like Checkstyle for Java.
5. **Functions return exit codes, not objects** — Use stdout for data, exit codes for status.
6. **Bash is glue** — Use it to orchestrate tools, not to write business logic.
