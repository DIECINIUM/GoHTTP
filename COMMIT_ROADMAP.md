# GoHTTP Meaningful Daily Commit Roadmap

This plan helps you push your local project to GitHub in clean, meaningful commits over multiple days instead of one large dump.

## Commit quality rules

Use this checklist for every commit:

- One purpose per commit.
- Include related files only.
- Use imperative commit messages (example: `Add HTTP request parser`).
- Ensure project still builds after each commit.
- Run tests whenever the commit touches core behavior.

## If your project is already committed in one big commit

If you already have all code in one commit, create a new branch and rebuild history using this plan.

```bash
git switch -c meaningful-history
# If needed, use an orphan branch for clean history:
# git switch --orphan meaningful-history
# git reset
```

Then follow the day-by-day commits below.

## Day-by-day commit plan (10 days)

### Day 1 - Project bootstrap

Files:
- `go.mod`
- `go.sum`
- `.gitignore`

Suggested commit message:
- `Initialize Go module and base project setup`

Commands:
```bash
git add go.mod go.sum .gitignore
git commit -m "Initialize Go module and base project setup"
```

### Day 2 - HTTP protocol core

Files:
- `internal/http/http.go`

Suggested commit message:
- `Implement core HTTP request parsing and response writing`

Commands:
```bash
git add internal/http/http.go
git commit -m "Implement core HTTP request parsing and response writing"
```

### Day 3 - Configuration system

Files:
- `internal/config/config.go`
- `config.json`

Suggested commit message:
- `Add config loading, validation, and env overrides`

Commands:
```bash
git add internal/config/config.go config.json
git commit -m "Add config loading, validation, and env overrides"
```

### Day 4 - Middleware and stats

Files:
- `internal/middleware/middleware.go`

Suggested commit message:
- `Add middleware chain with logging, recovery, and stats`

Commands:
```bash
git add internal/middleware/middleware.go
git commit -m "Add middleware chain with logging, recovery, and stats"
```

### Day 5 - Server runtime and routing

Files:
- `cmd/server/main.go`

Suggested commit message:
- `Build TCP server loop, routing, and graceful shutdown`

Commands:
```bash
git add cmd/server/main.go
git commit -m "Build TCP server loop, routing, and graceful shutdown"
```

### Day 6 - Static assets and sample API payload

Files:
- `static/index.html`
- `static/api.json`
- `static/readme.txt`

Suggested commit message:
- `Add static assets and sample API data for endpoints`

Commands:
```bash
git add static/index.html static/api.json static/readme.txt
git commit -m "Add static assets and sample API data for endpoints"
```

### Day 7 - Client and local test scripts

Files:
- `cmd/client/main.go`
- `test.sh`
- `test.ps1`

Suggested commit message:
- `Add TCP client and cross-platform endpoint test scripts`

Commands:
```bash
git add cmd/client/main.go test.sh test.ps1
git commit -m "Add TCP client and cross-platform endpoint test scripts"
```

### Day 8 - Automated tests

Files:
- `tests/http_test.go`

Suggested commit message:
- `Add unit and integration tests for HTTP behavior`

Commands:
```bash
git add tests/http_test.go
git commit -m "Add unit and integration tests for HTTP behavior"
```

### Day 9 - Containerization and local deployment

Files:
- `Dockerfile`
- `docker-compose.yml`

Suggested commit message:
- `Add Docker and docker-compose for containerized runs`

Commands:
```bash
git add Dockerfile docker-compose.yml
git commit -m "Add Docker and docker-compose for containerized runs"
```

### Day 10 - Documentation

Files:
- `README.md`
- `docs/http-protocol.md`

Suggested commit message:
- `Document architecture, endpoints, and protocol fundamentals`

Commands:
```bash
git add README.md docs/http-protocol.md
git commit -m "Document architecture, endpoints, and protocol fundamentals"
```

## Push strategy

After each day:

```bash
git push -u origin meaningful-history
```

If branch already tracks origin:

```bash
git push
```

## Optional cleanup before committing

Ignore OS metadata files in case they appear:

```gitignore
.DS_Store
```

Then remove existing tracked metadata if needed:

```bash
git rm --cached .DS_Store cmd/.DS_Store internal/.DS_Store
```

## Notes

- If one day feels too large, split it into two smaller commits (for example Day 5 into server boot + routing).
- Keep commit message style consistent across all days.
- This structure tells a clear project story: foundation -> core protocol -> runtime -> tests -> deployment -> docs.
