# CLAUDE.md — Fabric Codebase Guide

This file provides context for AI assistants (Claude Code and others) working on the Fabric codebase.

## Project Overview

Fabric (`github.com/danielmiessler/fabric`) is an open-source Go CLI tool and REST API for augmenting human capabilities using AI. It provides:
- A library of **252 curated AI patterns** (structured prompt templates)
- A unified interface to **21+ AI vendor backends** (OpenAI, Claude, Gemini, Ollama, Azure, Bedrock, etc.)
- **9 reasoning strategies** (chain-of-thought, reflection, tree-of-thought, etc.)
- A SvelteKit web frontend
- Session/context management for conversations
- Tools for YouTube, Spotify, Jina web extraction, speech-to-text, and more

**Current version**: v1.4.442
**Module path**: `github.com/danielmiessler/fabric`
**Go version**: 1.24+ (see `go.mod`)

---

## Repository Structure

```
/
├── cmd/
│   ├── fabric/              # Main CLI binary entry point
│   ├── code2context/        # Utility: converts code files to LLM context
│   ├── generate_changelog/  # Utility: generates CHANGELOG entries from PRs
│   └── to_pdf/              # Utility: converts content to PDF
├── internal/                # All private application code (not importable externally)
│   ├── cli/                 # CLI flag parsing and command dispatch
│   ├── core/                # PluginRegistry and Chatter (central orchestration)
│   ├── chat/                # ChatCompletionMessage types
│   ├── domain/              # Shared domain types (ChatRequest, ChatOptions, StreamUpdate)
│   ├── plugins/
│   │   ├── ai/              # Vendor interface + 21 AI backend implementations
│   │   │   ├── vendor.go    # Vendor interface definition
│   │   │   ├── vendors.go   # VendorsManager (multi-vendor lookup)
│   │   │   ├── anthropic/
│   │   │   ├── openai/
│   │   │   ├── azure/
│   │   │   ├── gemini/
│   │   │   ├── ollama/
│   │   │   ├── bedrock/
│   │   │   ├── codex/
│   │   │   ├── copilot/
│   │   │   ├── vertexai/
│   │   │   └── [others...]
│   │   ├── db/fsdb/         # File-system database for patterns, sessions, contexts
│   │   ├── strategy/        # Reasoning strategies manager
│   │   └── template/        # Template extension manager
│   ├── server/              # REST API server (Gin framework)
│   ├── tools/               # Integration tools (YouTube, Jina, Spotify, lang, etc.)
│   ├── i18n/                # Internationalization (9+ languages)
│   ├── log/                 # Debug logging utilities
│   └── util/                # Shared utility functions
├── data/
│   ├── patterns/            # 252 pattern directories (each with system.md + optional meta.md)
│   └── strategies/          # 9 JSON strategy definitions
├── web/                     # SvelteKit frontend (Skeleton UI + Tailwind CSS)
├── docs/                    # Documentation (REST API, integrations, setup guides)
├── scripts/
│   ├── docker/              # Dockerfile + docker-compose.yml
│   ├── installer/           # install.sh for Linux/macOS
│   └── pattern_descriptions/# Pattern metadata extraction scripts
├── completions/             # Shell completions (bash, zsh, fish)
├── nix/                     # Nix environment and formatting configuration
├── .github/workflows/       # CI/CD pipelines
├── go.mod / go.sum
├── flake.nix / flake.lock   # Nix reproducible builds
└── .goreleaser.yaml         # Cross-platform release automation
```

---

## Key Interfaces and Types

### Vendor Interface (`internal/plugins/ai/vendor.go`)

All AI backends implement this interface:

```go
type Vendor interface {
    plugins.Plugin                 // GetName() string, Configure() error
    ListModels(context.Context) ([]string, error)
    SendStream(context.Context, []*chat.ChatCompletionMessage, *domain.ChatOptions, chan domain.StreamUpdate) error
    Send(context.Context, []*chat.ChatCompletionMessage, *domain.ChatOptions) (string, error)
    NeedsRawMode(modelName string) bool
}
```

When **adding a new AI vendor**, implement this interface and register the client in `internal/core/plugin_registry.go` (`NewPluginRegistry` function).

### Core Domain Types (`internal/domain/domain.go`)

- `ChatRequest` — top-level request (pattern, context, session, model, vendor, etc.)
- `ChatOptions` — model parameters (temperature, top-p, presence penalty, model name, etc.)
- `StreamUpdate` — single chunk from a streaming response

### PluginRegistry (`internal/core/plugin_registry.go`)

Central singleton holding references to all subsystems:
- `VendorManager` — currently-configured vendors
- `VendorsAll` — all registered vendors (for listing)
- `PatternsLoader` — loads patterns from FSDB
- `Db` — file-system database (`fsdb.Db`)
- `Strategies`, `YouTube`, `Jina`, `Spotify`, `Language`, etc.

---

## Development Workflows

### Build

```bash
go build -o fabric ./cmd/fabric
```

### Run tests

```bash
go test ./...
go test -v ./internal/cli/...   # specific package
```

### First-time setup

```bash
./fabric --setup    # creates ~/.config/fabric/.env with API keys
```

### REST API server

```bash
./fabric --serve            # starts on default port
./fabric --serve --port 8080
```

### Web frontend

```bash
cd web
npm install
npm run dev     # development server
npm run build   # production build
```

### Docker

```bash
cd scripts/docker
docker compose up
```

---

## CI/CD Pipeline

CI runs on push/PR to `main` (ignoring `data/patterns/**` and `*.md` changes):

1. `go test -v ./...` — all Go tests must pass
2. `modernize` check — `golang.org/x/tools/go/analysis/passes/modernize` flags outdated Go idioms
3. Nix formatting check — `nix flake check` enforces `gofmt` and consistent style

**CI will fail** if you use deprecated Go idioms (e.g., `interface{}` instead of `any`, old slice patterns). Run the modernize linter locally before pushing:

```bash
go run golang.org/x/tools/go/analysis/passes/modernize/cmd/modernize@latest ./...
```

Release pipeline triggers on `v*` tags via `.goreleaser.yaml`, building binaries for macOS (arm64/amd64), Linux (arm64/amd64), and Windows (amd64).

---

## Code Conventions

### Go Style

- Standard `gofmt` formatting (enforced by CI)
- Packages: lowercase, single-word (e.g., `cli`, `core`, `fsdb`)
- Types: PascalCase (`PluginRegistry`, `ChatRequest`)
- Methods: camelCase (`GetName()`, `Configure()`, `SendStream()`)
- Use `any` instead of `interface{}` (enforced by modernize check)
- Use `context.Context` as the first parameter for all methods that do I/O
- Wrap errors with context: `fmt.Errorf("doing X: %w", err)`
- Co-locate unit tests: `foo.go` and `foo_test.go` in the same package

### Commit Messages

Follow conventional commits format:

```
feat: add new vendor for XYZ
fix: resolve streaming deadlock in Ollama client
docs: update REST API endpoint documentation
refactor: extract OAuth logic from Codex client
chore(release): Update version to v1.4.443
```

### Pull Requests

- **Keep PRs small and focused** — PRs touching 50+ files without clear functional justification will be rejected
- Break large refactors into small, independently reviewable slices
- For sweeping style/idiom changes, open an issue first to discuss with maintainers
- After opening a PR, generate a changelog entry:

```bash
go run ./cmd/generate_changelog --ai-summarize --incoming-pr YOUR_PR_NUMBER
```

---

## Adding a New AI Vendor

1. Create `internal/plugins/ai/<vendorname>/` directory
2. Implement the `Vendor` interface (see `internal/plugins/ai/vendor.go`)
3. Register in `internal/core/plugin_registry.go` → `NewPluginRegistry()` vendors slice
4. Add i18n strings in `internal/i18n/locales/` if the vendor has setup/auth prompts
5. Add documentation in `docs/`
6. Write tests: `internal/plugins/ai/<vendorname>/plugin_test.go`

Reference implementation: `internal/plugins/ai/anthropic/` or `internal/plugins/ai/openai/`

---

## Adding a New Pattern

Patterns live in `data/patterns/<pattern-name>/`:

- `system.md` — the system prompt (required)
- `meta.md` — optional metadata (description, tags)
- `user.md` — optional default user message

Pattern names use lowercase with underscores (e.g., `extract_wisdom`, `summarize`).

---

## File System Database (FSDB)

Fabric stores user data in `~/.config/fabric/`:

```
~/.config/fabric/
├── .env              # API keys and configuration
├── patterns/         # Custom user patterns (override data/patterns/)
├── sessions/         # Conversation session history
├── contexts/         # Reusable context files
└── strategies/       # Custom strategies
```

The `fsdb.Db` struct in `internal/plugins/db/fsdb/db.go` manages all file I/O for these directories.

---

## Internationalization

- Translation function: `i18n.T("key")` or `i18n.T("key", arg1, arg2)`
- Locale files: `internal/i18n/locales/<lang>.json`
- Supported languages: English, Spanish, French, German, Italian, Japanese, Portuguese, Chinese (Simplified & Traditional), Persian
- When adding user-facing strings (setup prompts, error messages), add translations to all locale files

---

## Testing Notes

- Use `github.com/stretchr/testify/assert` for assertions
- Mock external API calls — do not make real network requests in tests
- The `dryrun` vendor (`internal/plugins/ai/dryrun/`) exists for testing the chat pipeline without real API calls
- Test files follow the `_test.go` naming convention and are co-located with source files

---

## Important Files Reference

| File | Purpose |
|------|---------|
| `cmd/fabric/main.go` | Binary entry point, passes version to `cli.Cli()` |
| `cmd/fabric/version.go` | Version constant (`v1.4.442`) |
| `internal/cli/cli.go` | Top-level command dispatch |
| `internal/cli/flags.go` | All CLI flag definitions |
| `internal/core/plugin_registry.go` | Initializes and wires all plugins |
| `internal/core/chatter.go` | Core chat completion handler |
| `internal/plugins/ai/vendor.go` | `Vendor` interface definition |
| `internal/plugins/ai/vendors.go` | `VendorsManager` multi-vendor registry |
| `internal/domain/domain.go` | Shared data types |
| `internal/server/serve.go` | REST API server setup (Gin) |
| `internal/plugins/db/fsdb/db.go` | File-system database |
| `data/patterns/` | All 252 built-in patterns |
| `data/strategies/` | All 9 reasoning strategies |
| `docs/rest-api.md` | REST API endpoint reference |
| `docs/CONTRIBUTING.md` | Contribution guidelines |
| `.goreleaser.yaml` | Release build configuration |
| `.github/workflows/ci.yml` | CI pipeline definition |
