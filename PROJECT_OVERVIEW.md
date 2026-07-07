# The Sentinel - Project Overview

This file combines the project overview, implementation explanation, interview talking points, setup instructions, runtime behavior, configuration options, API usage, testing approach, and verification notes for **The Sentinel**.

It is written so that two different audiences can understand the project:

- **HR or non-technical interviewer:** what the project is, why it matters, and what problem it solves.
- **Technical verifier or engineering interviewer:** how the system is built, how the modules work, how requests flow through the application, and how quality is validated.

## 1. Project Summary

**Project name:** The Sentinel

**Project type:** Automated code review and pull request risk analysis platform

**Main technology:** Python 3.13, FastAPI, asyncio, scikit-learn, optional NVIDIA NIM/OpenAI-compatible LLM integration, optional GitHub App integration

**Main purpose:** The Sentinel receives pull request or code review events, analyzes the submitted code, detects security risks, technical debt, semantic duplication, and documentation quality issues, then produces a structured report that helps reviewers make faster and more consistent decisions.

In simple terms:

> The Sentinel is an automated code auditing system that checks pull requests for risky code, complex logic, duplicate implementation, and weak documentation. It gives developers a clear review report so human reviewers can focus on judgment instead of repeating basic checks manually.

## 2. Problem The Project Solves

Manual code review is important, but reviewers often spend time checking repetitive issues:

- Is there a hardcoded secret?
- Is SQL being built unsafely?
- Is the function too complex?
- Was similar logic copied from somewhere else?
- Is the documentation missing setup or usage instructions?
- Does this pull request need a higher level of attention?

The Sentinel automates that first review pass. It does not replace human review. Instead, it supports reviewers by surfacing likely problems early and consistently.

The business value is:

- Reduces repetitive manual review effort.
- Helps catch common security mistakes before merge.
- Improves consistency across pull request reviews.
- Makes technical debt visible with measurable scores.
- Supports optional AI explanations and fix suggestions.
- Can fit into GitHub workflows by posting review comments.

## 3. High-Level Architecture

The project follows a clean architecture style. Each layer has a separate responsibility.

```text
FastAPI API layer
    -> Application orchestration layer
        -> Domain services and entities
        <- Infrastructure implementations
    -> Async worker layer
```

### Layer Responsibilities

| Layer | Responsibility |
|---|---|
| API | Receives HTTP requests, validates payloads, and routes work to the application layer. |
| Application | Coordinates use cases, risk assessment, report generation, LLM enrichment, document review, translation, and queueing. |
| Domain | Contains the core business logic such as findings, severity levels, debt scoring, security rules, semantic detection, and document checks. |
| Infrastructure | Contains external or library-backed components such as embeddings, LLM providers, GitHub client, and translation support. |
| Workers | Processes queued jobs asynchronously so the API can respond quickly. |
| Tests | Validates behavior, API contracts, resilience, concurrency, and hardening scenarios. |

## 4. Request Flow

The system supports two main flows.

### Flow A: Queue-Based Pull Request Processing

This is used when the webhook receives pull request metadata such as repository, PR number, author, and files, but no direct code string.

```text
POST /webhook
    -> webhook_controller
    -> AuditOrchestrator.enqueue_pull_request()
    -> JobQueue.enqueue()
    -> BackgroundWorker.start()
    -> ProcessPullRequestUseCase.execute()
    -> RiskEngine.assess_resilient()
    -> ReportService.generate_report()
```

The API returns:

```json
{
  "status": "queued"
}
```

This keeps the HTTP request fast while the worker processes the job in the background.

### Flow B: Synchronous Code Analysis

This is used when the webhook payload contains a direct `code` field.

```text
POST /webhook with code
    -> webhook_controller
    -> RiskEngine.assess()
    -> SecurityService.analyze()
    -> DebtService.evaluate_debt()
    -> optional SemanticService.detect_duplicates()
    -> AuditOrchestrator.run_full_review()
    -> optional LLM enrichment
    -> optional DocumentService checks
    -> ReportService.format_report()
    -> optional translation
    -> optional GitHub comment
```

The API returns a complete result:

```json
{
  "status": "processed",
  "risk": "HIGH",
  "findings": [],
  "report": "# Sentinel AI Code Review..."
}
```

## 5. Main Features

### 5.1 Security Scanning

The security scanner is implemented in `sentinel/domain/services/security_service.py`.

It uses regex-based rules and custom SQL checks to identify risky code patterns. Each finding is mapped to:

- Rule name
- Matched code snippet
- Severity level
- Security category
- OWASP category
- Description
- Recommendation
- Line number

Security checks include:

| Check | Example Risk | Severity |
|---|---|---|
| OpenAI-style API key pattern | Hardcoded secret | HIGH |
| AWS access key pattern | Hardcoded cloud credential | HIGH |
| `api_key = "..."` | Secret stored in source code | HIGH |
| `password = "..."` | Hardcoded password | HIGH |
| `os.system(user_input)` | Command injection | CRITICAL |
| `subprocess` with `shell=True` | Unsafe shell execution | MEDIUM |
| `eval()` | Dynamic code execution | MEDIUM |
| `exec()` | Dynamic code execution | MEDIUM |
| SQL string concatenation | SQL injection risk | MEDIUM |
| SQL f-string interpolation | SQL injection risk | CRITICAL |

The scanner also maps vulnerability types to OWASP-style categories, for example:

- Injection -> A03: Injection
- Sensitive Data Exposure -> A02: Cryptographic Failures
- Security Misconfiguration -> A05: Security Misconfiguration
- Software and Data Integrity Failures -> A08

### 5.2 Technical Debt Analysis

The technical debt scanner is implemented in `sentinel/domain/services/debt_service.py`.

It calculates:

- **Cyclomatic-style complexity:** based on decision keywords such as `if`, `elif`, `for`, `while`, `except`, `and`, `or`, and `case`.
- **Lines of code:** counts non-empty lines.
- **Maintainability score:** starts from 100 and subtracts based on complexity and line count.
- **Debt severity:** LOW, MEDIUM, or HIGH.

Severity rules:

| Complexity | Severity |
|---|---|
| Less than 8 | LOW |
| 8 to 15 | MEDIUM |
| Greater than 15 | HIGH |

Maintainability formula:

```text
score = 100 - (complexity * 5) - (lines_of_code * 0.1)
```

The score is clamped between 0 and 100.

### 5.3 Semantic Similarity Detection

Semantic duplicate detection is implemented in:

- `sentinel/domain/services/semantic_service.py`
- `sentinel/infrastructure/semantic/embedding_engine.py`

The process is:

1. Code is tokenized into lowercase alphanumeric tokens.
2. Tokens are converted into a text string.
3. `HashingVectorizer` from scikit-learn creates a 128-dimensional embedding.
4. Cosine similarity compares the new code against existing code snippets.
5. If similarity is above `0.9`, the system creates a HIGH severity semantic duplicate finding.

This helps catch copied or near-copied logic that may increase maintenance cost.

### 5.4 Documentation Review

Documentation checks are implemented in `sentinel/domain/services/document_service.py`.

For documentation files (`.md`, `.txt`), it checks:

- Empty README files.
- Missing installation instructions.
- Missing usage, example, or how-to-run guidance.

For code strings, it checks:

- Missing module-level docstring or header comment.
- Missing function/class docstrings.
- Low docstring coverage.
- No inline comments in non-trivial code.

These findings use the `documentation` finding type and are included in the final report when document review is enabled.

### 5.5 Optional LLM Enrichment

LLM support is implemented in:

- `sentinel/infrastructure/llm/llm_service.py`
- `sentinel/infrastructure/llm/nim_provider.py`
- `sentinel/infrastructure/llm/base.py`

When enabled and configured with an API key, the LLM can add:

- Explanation of a detected issue.
- Suggested secure fix.
- Optional translation support through the translator.

The LLM is deliberately safe by design:

- It only runs when enabled.
- It requires a provider and API key.
- It has a maximum call budget per request.
- It only enriches MEDIUM, HIGH, or CRITICAL issues.
- If the provider fails, returns empty output, or is missing, the system returns fallback text instead of crashing.

Fallback values:

```text
Explanation: Potential security issue detected. Review code manually.
Fix: Use parameterized queries or validate input.
```

### 5.6 Optional Translation

Translation is implemented in `sentinel/infrastructure/translation/translator.py`.

Supported language labels:

- Hindi
- Kannada
- Tamil
- Telugu

The current orchestrator appends Hindi and Kannada versions when `ENABLE_TRANSLATION=true`. Translation uses the LLM service and preserves markdown headings, bullets, and code blocks where possible.

### 5.7 Optional GitHub Comment Posting

GitHub support is implemented in `sentinel/infrastructure/github/github_client.py`.

When enabled and configured, The Sentinel can post the generated report as a pull request comment.

The GitHub client:

- Builds a GitHub App JWT.
- Requests an installation token.
- Caches the installation token until close to expiry.
- Posts comments to the PR issue comments endpoint.
- Fails safely by returning `False` if credentials or network calls fail.

## 6. API Endpoints

### `GET /`

Simple service check.

Response:

```json
{
  "message": "The Sentinel is running"
}
```

### `GET /health`

Detailed health check endpoint.

Response:

```json
{
  "status": "ok"
}
```

### `POST /webhook`

Receives pull request or code review payloads.

#### Queue-Only Example

```json
{
  "repo": "demo-repo",
  "pr_number": 12,
  "author": "developer",
  "files": ["main.py", "README.md"]
}
```

Response:

```json
{
  "status": "queued"
}
```

#### Synchronous Code Analysis Example

```json
{
  "repo": "demo-repo",
  "pr_number": 12,
  "author": "developer",
  "code": "query = f\"SELECT * FROM users WHERE id = {user_id}\""
}
```

Example response shape:

```json
{
  "status": "processed",
  "risk": "CRITICAL",
  "findings": [
    {
      "type": "security",
      "category": "Injection",
      "owasp_category": "A03: Injection",
      "severity": "CRITICAL",
      "description": "Dynamic SQL query interpolation detected.",
      "file": "unknown",
      "line": 1,
      "recommendation": "Use parameterized queries with bound parameters.",
      "explanation": "Potential security issue detected. Review code manually.",
      "fix_suggestion": "Use parameterized queries or validate input."
    }
  ],
  "report": "# Sentinel AI Code Review..."
}
```

## 7. Payload Fields And What Each Option Does

### Webhook Payload Fields

| Field | Type | Purpose |
|---|---|---|
| `repo` | string | Repository name or owner/repo value. Used for queueing and GitHub comment context. |
| `pr_number` | integer | Pull request number. Used for reports and GitHub comments. |
| `author` | string | Pull request author. Used as metadata and owner fallback. |
| `files` | list | List of changed files. Used for document review and queue metadata. |
| `code` | string | Direct code content. If present, the request is processed synchronously. |

### Behavior Based On Payload

| Payload Condition | Behavior |
|---|---|
| Has `repo`, `pr_number`, `author`, or `files`, but no `code` | Job is queued and processed by background worker. |
| Has direct `code` | Code is analyzed immediately and full report is returned. |
| Has GitHub-style `repository`, `pull_request`, or `sender` objects | Controller extracts repo, owner, PR number, author, and files when available. |
| Has file objects with `content` or `patch` | File contents are used for document review. |

## 8. Environment Variables And Configuration Options

Configuration is implemented in `sentinel/config/settings.py`.

| Variable | Default | Purpose |
|---|---|---|
| `NVIDIA_API_KEY` | `None` | API key used by the NVIDIA NIM LLM provider. |
| `ENABLE_LLM` | `true` | Enables LLM enrichment if an API key is available. |
| `LLM_MAX_CALLS` | `1` | Maximum LLM calls per request. Prevents uncontrolled usage. |
| `LLM_TIMEOUT` | `5.0` | Timeout for LLM provider calls. |
| `ENABLE_GITHUB` | `true` | Enables GitHub comment posting when credentials are present. |
| `ENABLE_TRANSLATION` | `false` | Enables translated report sections. |
| `ENABLE_DOC_REVIEW` | `true` | Enables documentation quality checks. |
| `GITHUB_APP_ID` | `None` | GitHub App ID for authentication. |
| `GITHUB_INSTALLATION_ID` | `None` | GitHub App installation ID. |
| `GITHUB_PRIVATE_KEY` | `None` | GitHub App private key. Escaped `\n` values are converted to real newlines. |
| `GITHUB_API_BASE_URL` | `https://api.github.com` | GitHub API base URL. Can be changed for enterprise/test setups. |

Important behavior:

- Boolean variables accept values such as `1`, `true`, `yes`, or `on`.
- Invalid integers/floats fall back to safe defaults.
- Empty strings are treated as missing values.
- Optional features are skipped safely if required configuration is unavailable.

## 9. Risk Scoring Logic

Risk aggregation is implemented in `sentinel/application/risk_engine.py`.

The `RiskEngine` combines:

- Technical debt severity
- Security severity
- Semantic similarity severity

Overall severity rules:

| Condition | Overall Severity |
|---|---|
| Any CRITICAL security issue | CRITICAL |
| Any HIGH semantic duplicate | HIGH |
| Any HIGH security issue | HIGH |
| HIGH technical debt | HIGH |
| MEDIUM security or MEDIUM technical debt | MEDIUM |
| Otherwise | LOW |

This means security issues receive the strongest influence, while debt and duplication still affect the final score.

## 10. Report Format

Report formatting is implemented in `sentinel/application/report_service.py`.

The full report contains:

- Title: `Sentinel AI Code Review`
- Risk score
- Security issues
- AI explanations if available
- Fix suggestions if available
- Documentation issues
- Technical debt metrics
- Semantic similarity metrics

Example report structure:

````markdown
# Sentinel AI Code Review

## Risk Score: HIGH

## Security Issues
- Possible API key assignment in application code. (Severity: HIGH)

## Explanation
- Potential security issue detected. Review code manually.

## Fix Suggestion
```python
Use parameterized queries or validate input.
```

## Documentation Issues
- Documentation is missing usage guidance. (Severity: MEDIUM)

## Technical Debt
- Complexity: 10
- Maintainability: 48.20

## Semantic Similarity
- Similar findings detected: 1
````

## 11. Important Files And What They Do

| File | Purpose |
|---|---|
| `main.py` | Creates the FastAPI app, starts the background worker during lifespan, registers routers, and wires the orchestrator dependency. |
| `sentinel/api/webhook_controller.py` | Handles webhook payloads, chooses queue vs synchronous processing, extracts GitHub-style payload data, and triggers optional integrations. |
| `sentinel/api/health_controller.py` | Provides `/health` and stabilizes FastAPI validation schema for snapshot tests. |
| `sentinel/config/settings.py` | Reads environment variables and converts them into safe typed settings. |
| `sentinel/application/audit_orchestrator.py` | Coordinates queueing, LLM enrichment, document review, report building, and translation. |
| `sentinel/application/risk_engine.py` | Combines debt, security, and semantic analysis into one severity score. |
| `sentinel/application/report_service.py` | Generates compact and full markdown reports. |
| `sentinel/application/use_cases/process_pull_request.py` | Background use case for queued PR processing. Handles payload limits and resilient assessment. |
| `sentinel/domain/entities/finding.py` | Defines the `Finding` dataclass used across engines and reports. |
| `sentinel/domain/entities/pull_request.py` | Defines the `PullRequest` entity. |
| `sentinel/domain/value_objects/severity_level.py` | Defines LOW, MEDIUM, HIGH, and CRITICAL severity values. |
| `sentinel/domain/services/security_service.py` | Detects vulnerability patterns and maps them to severity and OWASP categories. |
| `sentinel/domain/services/debt_service.py` | Calculates complexity, maintainability, and technical debt severity. |
| `sentinel/domain/services/semantic_service.py` | Detects duplicate/similar code using embeddings and cosine similarity. |
| `sentinel/domain/services/document_service.py` | Checks README/documentation completeness and code documentation quality. |
| `sentinel/infrastructure/semantic/embedding_engine.py` | Uses scikit-learn `HashingVectorizer` and cosine similarity for semantic comparison. |
| `sentinel/infrastructure/llm/llm_service.py` | Provides safe LLM calls, fallback handling, and request budgeting. |
| `sentinel/infrastructure/llm/nim_provider.py` | Calls NVIDIA NIM/OpenAI-compatible chat completion API. |
| `sentinel/infrastructure/github/github_client.py` | Authenticates as a GitHub App and posts PR comments. |
| `sentinel/infrastructure/translation/translator.py` | Uses LLM service to translate markdown reports. |
| `sentinel/workers/job_queue.py` | Async FIFO queue wrapper. |
| `sentinel/workers/background_worker.py` | Continuously dequeues jobs and processes them in the background. |
| `sentinel/tests/` | Unit, integration, contract, hardening, and edge-case tests. |
| `mutation.Dockerfile` | Docker workflow for mutation testing. |
| `pyproject.toml` | Build, pytest, coverage, and mutmut configuration. |
| `requirements.txt` | Runtime and test dependencies. |

## 12. Project Structure

```text
main.py
pyproject.toml
requirements.txt
mutation.Dockerfile
README.md
PROJECT_CONTEXT.md
THE_SENTINEL_COMPLETE_PROJECT_GUIDE.md
sentinel/
  api/
    health_controller.py
    webhook_controller.py
  application/
    audit_orchestrator.py
    report_service.py
    risk_engine.py
    use_cases/
      process_pull_request.py
  config/
    settings.py
  domain/
    entities/
      finding.py
      pull_request.py
    services/
      debt_service.py
      document_service.py
      security_service.py
      semantic_service.py
    value_objects/
      severity_level.py
  infrastructure/
    github/
      github_client.py
    llm/
      base.py
      llm_service.py
      nim_provider.py
      openai_provider.py
    semantic/
      embedding_engine.py
    translation/
      translator.py
  monitoring/
    logger.py
  workers/
    background_worker.py
    job_queue.py
  tests/
    fixtures/
    hardening/
    snapshots/
```

## 13. How The Application Is Made

### FastAPI App Setup

`main.py` creates a FastAPI app named **The Sentinel**. It also creates:

- One shared `JobQueue`
- One `AuditOrchestrator`
- One `BackgroundWorker`

During application startup, FastAPI's lifespan handler starts the background worker as an async task:

```text
startup -> create background_worker.start() task
shutdown -> cancel worker task
```

This means the API and worker run in the same process during local development.

### Dependency Wiring

The webhook controller defines dependency factory functions such as:

- `get_orchestrator`
- `get_risk_engine`
- `get_llm_service`
- `get_report_service`
- `get_document_service`
- `get_translator`
- `get_github_client`

In `main.py`, `get_orchestrator` is overridden so the route uses the shared application orchestrator.

This makes the code easier to test because tests can replace dependencies with mocks or fakes.

### Async Queue And Worker

`JobQueue` wraps `asyncio.Queue`.

The worker:

1. Builds the semantic embedding engine.
2. Builds the risk engine and report service.
3. Waits for jobs.
4. Processes each job.
5. Logs and prints the generated report.
6. Continues running even if one job fails.

This design prevents one bad job from stopping the worker loop.

### Domain-First Logic

The domain layer does not depend on FastAPI. For example:

- `SecurityService` receives a string and returns findings.
- `DebtService` receives a string and returns complexity, maintainability, and severity.
- `SemanticService` receives code strings and returns duplicate findings.

That separation makes the core logic testable without running a web server.

## 14. Reliability And Safety Decisions

The project includes several defensive design choices:

- Invalid queue payloads raise clear type errors.
- Optional LLM failures fall back to safe messages.
- Optional GitHub failures do not crash webhook processing.
- Background worker catches exceptions and continues.
- Risk engine has a resilient mode that defaults to LOW if an engine fails.
- Large code payloads are truncated at 2 MB in queued processing.
- Small payloads have a latency warning threshold.
- Settings parsing handles invalid environment values safely.
- OpenAPI schema is snapshot-tested for contract stability.

These are important points for a technical interview because they show production thinking, not just feature implementation.

## 15. Setup Instructions

Create and activate a virtual environment.

Windows PowerShell:

```powershell
python -m venv venv
venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Linux/macOS:

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Run the app:

```bash
uvicorn main:app --reload
```

Open:

```text
http://127.0.0.1:8000
http://127.0.0.1:8000/health
http://127.0.0.1:8000/docs
```

## 16. Example Usage

### Health Check

```bash
curl http://127.0.0.1:8000/health
```

### Queue A PR Job

```bash
curl -X POST http://127.0.0.1:8000/webhook ^
  -H "Content-Type: application/json" ^
  -d "{\"repo\":\"demo\",\"pr_number\":1,\"author\":\"user\",\"files\":[\"main.py\"]}"
```

### Analyze Code Immediately

```bash
curl -X POST http://127.0.0.1:8000/webhook ^
  -H "Content-Type: application/json" ^
  -d "{\"repo\":\"demo\",\"pr_number\":1,\"author\":\"user\",\"code\":\"query = f\\\"SELECT * FROM users WHERE id = {user_id}\\\"\"}"
```

## 17. Testing And Quality

The project has a substantial pytest suite under `sentinel/tests`.

Test categories include:

- API endpoint behavior
- Webhook controller behavior
- Risk engine behavior
- Security scanner rules
- Technical debt scoring
- Semantic similarity detection
- LLM fallback and provider behavior
- GitHub client behavior
- Settings parsing
- Report formatting
- OpenAPI contract snapshots
- Hardening tests for concurrency, fault injection, performance, regex stability, and worker lifecycle

Run all tests:

```bash
pytest -x
```

Run with coverage:

```bash
pytest --cov=sentinel --cov-branch --cov-report=term-missing
```

Run hardening tests:

```bash
pytest sentinel/tests/hardening/ -v
```

## 18. Mutation Testing

Mutation testing checks whether tests are strong enough to catch small code changes.

Docker workflow:

```bash
docker build -f mutation.Dockerfile -t sentinel-mutmut .
docker run --rm sentinel-mutmut
```

Persist mutation results:

```bash
docker run --rm -v sentinel-mutmut-data:/app sentinel-mutmut
docker run --rm -v sentinel-mutmut-data:/app sentinel-mutmut results
```

Local workflow:

```bash
pip install mutmut
mutmut run
mutmut results
```

Mutation settings are in `pyproject.toml`.

Targets:

- `sentinel/domain/`
- `sentinel/application/`
- `sentinel/infrastructure/`

## 19. How To Explain This To HR

Use this simple version:

> The Sentinel is a backend project that automates the first pass of code review. It receives pull request data, scans code for security issues, complex logic, duplicate code, and weak documentation, then creates a clear report for developers. I built it with FastAPI, clean architecture, background workers, and multiple analysis engines so it is modular, testable, and reliable.

If HR asks why it matters:

> It saves review time and improves code quality by catching repeated categories of issues before a human reviewer spends time on them.

If HR asks what you personally learned:

> I learned how to design a backend system with clear layers, background processing, optional integrations, and strong automated tests. I also learned how to make optional AI features fail safely so the core system continues working.

## 20. How To Explain This To A Technical Interviewer

Use this version:

> The Sentinel is an event-driven FastAPI service for pull request auditing. The API receives webhooks, either queues PR metadata for background processing or synchronously analyzes direct code payloads. The application layer coordinates a risk engine that aggregates security findings, technical debt metrics, semantic duplicate detection, and documentation checks. Optional LLM, translation, and GitHub comment integrations are isolated in the infrastructure layer and guarded with fallbacks. The domain layer stays framework-independent, which makes the analysis logic easy to test.

Good technical points to mention:

- Clean architecture separates API, application, domain, infrastructure, and worker concerns.
- Security rules are mapped to severity and OWASP categories.
- Technical debt is scored using complexity and maintainability metrics.
- Semantic similarity uses scikit-learn embeddings and cosine similarity.
- Optional LLM enrichment has call budgeting and fallback behavior.
- GitHub integration uses GitHub App authentication and token caching.
- Background processing uses `asyncio.Queue`.
- Hardening tests validate edge cases, concurrency, performance, and failure paths.

## 21. Strengths Of The Project

- Clear modular architecture.
- Multiple independent analysis engines.
- FastAPI-based API surface with OpenAPI support.
- Async background processing.
- Optional AI features without making AI a hard dependency.
- GitHub workflow compatibility.
- Good test coverage and hardening mindset.
- Easy to extend with more scanners in the future.

## 22. Current Limitations

This is also useful to mention honestly in interviews.

- Security scanning is regex/rule-based, so it may produce false positives or miss complex vulnerabilities.
- Semantic similarity uses lightweight hashing embeddings, not deep code-aware embeddings.
- The background worker currently logs/prints reports instead of storing them in a database.
- GitHub posting requires proper GitHub App credentials.
- LLM features require API configuration and are intentionally optional.
- Queue processing and API run in the same process for local setup; production could split workers into separate services.

## 23. Possible Future Improvements

- Add persistent storage for jobs, reports, and audit history.
- Add retry and dead-letter queue behavior for failed jobs.
- Add repository checkout and diff parsing for full GitHub PR analysis.
- Add SARIF output for security tool interoperability.
- Add more language-specific static analysis rules.
- Add authentication for webhook endpoints.
- Add dashboard UI for audit results.
- Add deeper code embeddings or AST-based similarity analysis.
- Add configurable rule severity and allow/ignore lists.

## 24. One-Line Pitch

The Sentinel is an automated pull request auditing system that combines security checks, code-quality analysis, duplicate-code detection, documentation review, and optional AI explanations to produce clear developer-facing review reports.

## 25. Verification Checklist

A verifier can confirm the project by checking:

- `uvicorn main:app --reload` starts the FastAPI app.
- `GET /health` returns `{"status":"ok"}`.
- `POST /webhook` without code returns `{"status":"queued"}`.
- `POST /webhook` with unsafe code returns `status: processed`, a risk score, findings, and a markdown report.
- `pytest -x` runs the test suite.
- `pytest --cov=sentinel --cov-branch --cov-report=term-missing` reports coverage.
- `mutation.Dockerfile` supports mutation testing.
- Environment variables can enable or disable LLM, GitHub, translation, and document review behavior.
