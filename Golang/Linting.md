# Golang Linting

---

## Tool: `golangci-lint`

`golangci-lint` runs multiple linters in parallel and is the standard for Go projects.

```bash
# Install
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest

# Run
golangci-lint run ./...

# Run with auto-fix where possible
golangci-lint run --fix ./...
```

---

## Recommended Configuration

```yaml
# .golangci.yml
run:
  timeout: 5m
  go: "1.22"

linters:
  enable:
    # Correctness
    - errcheck        # Check all errors are handled
    - gosimple        # Simplification suggestions
    - govet           # go vet checks
    - ineffassign     # Detect ineffectual assignments
    - staticcheck     # Comprehensive static analysis
    - unused          # Unused code
    - bodyclose       # HTTP response body not closed
    - contextcheck    # Context passed correctly
    - exhaustive      # Missing switch cases on enums
    - noctx           # http.NewRequest without context
    - rowserrcheck    # sql.Rows.Err() not checked
    - sqlclosecheck   # sql.Rows/Stmt not closed

    # Style
    - gofmt           # Code is formatted
    - goimports       # Imports are organized
    - revive          # General linting rules
    - gocritic        # Opinionated style checks

    # Security
    - gosec           # Security checks

    # Complexity
    - cyclop          # Cyclomatic complexity
    - funlen          # Function length
    - gocognit        # Cognitive complexity
    - nestif          # Deeply nested ifs

    # Error handling
    - wrapcheck       # Errors from external packages must be wrapped
    - errorlint       # Correct usage of errors.Is/As

linters-settings:
  cyclop:
    max-complexity: 10
  funlen:
    lines: 80
    statements: 50
  gocognit:
    min-complexity: 15
  gosec:
    excludes:
      - G115   # Adjust based on your needs
  wrapcheck:
    ignorePackageGlobs:
      - "github.com/yourorg/yourproject/*"  # Don't require wrapping internal errors
  revive:
    rules:
      - name: exported
        arguments: ["checkPrivateReceivers", "sayRepetitiveInsteadOfStutters"]
      - name: error-return
      - name: error-naming
      - name: var-naming

issues:
  exclude-rules:
    # Don't enforce wrapcheck in test files
    - path: _test\.go
      linters:
        - wrapcheck
        - funlen
        - gosec
    # Allow long lines in generated code
    - path: mock_
      linters:
        - funlen
  max-issues-per-linter: 0
  max-same-issues: 0
```

---

## Linter Descriptions

| Linter | What It Catches |
|--------|----------------|
| `errcheck` | Unhandled errors — the most important Go lint |
| `staticcheck` | Dead code, incorrect API usage, simplifications |
| `gosec` | Security issues: hardcoded creds, weak crypto, SQL injection |
| `govet` | Suspicious constructs that `go vet` flags |
| `exhaustive` | Missing cases in `switch` on custom enum types |
| `wrapcheck` | Errors from external packages returned unwrapped |
| `errorlint` | Using `==` instead of `errors.Is`, type assertion instead of `errors.As` |
| `bodyclose` | HTTP response body left open (resource leak) |
| `cyclop` | Functions with cyclomatic complexity > threshold |
| `funlen` | Functions exceeding line/statement count limit |
| `nestif` | Deeply nested if blocks |

---

## CI Integration

```yaml
# GitHub Actions
- name: Run golangci-lint
  uses: golangci/golangci-lint-action@v4
  with:
    version: latest
    args: --timeout=5m
```

```makefile
# Makefile
lint:
    golangci-lint run ./...

lint-fix:
    golangci-lint run --fix ./...
```

---

## `go vet` and `go fmt`

These are built-in and should always pass:

```bash
# Format all files
gofmt -w .

# Or with import sorting
goimports -w .

# Run vet
go vet ./...
```

- `gofmt` is non-negotiable — Go has one canonical format.
- Configure your IDE to run `goimports` on save.
- CI should fail if `gofmt -l .` outputs any files.

---

## Pre-Commit Hook

```yaml
# .pre-commit-config.yaml
repos:
  - repo: local
    hooks:
      - id: golangci-lint
        name: golangci-lint
        entry: golangci-lint run
        language: system
        types: [go]
        pass_filenames: false

      - id: go-fmt
        name: go fmt
        entry: gofmt -l -w
        language: system
        types: [go]
```

---

## Handling False Positives

```go
// Suppress a specific linter with a comment (use sparingly)
//nolint:errcheck // Intentionally ignoring close error on best-effort cleanup
defer f.Close()

// Suppress with reason — required in some team configs
//nolint:gosec // G204: this input is validated and sanitized above
cmd := exec.Command(binary, args...)
```

Document *why* a lint is suppressed — never suppress without a reason.

---

## Related
- [[Naming-Convention|Golang Naming Convention]]
- [[Testing|Golang Testing]]
- [[Error-Handling|Golang Error Handling]]
