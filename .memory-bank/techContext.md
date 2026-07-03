## Technologies

### Core Technologies

- **Language**: Go 1.23.0 (check `.go-version` for exact version)
- **Module System**: Go Modules
- **Build Tool**: GNU Make
- **Package Manager**: Go Modules (go.mod/go.sum)

### Development Tools

- **Testing Framework**: `gotestsum` v1.10.0
- **Mocking Library**: `mockery` v2.36.1
- **Linter**: `golangci-lint` v1.64.7
- **Code Formatter**: `gofmt` (standard library)
- **Dependency Verification**: `go mod verify`

### Cloud Provider SDKs

- **AWS**: `github.com/aws/aws-sdk-go` v1.44.122
- **Azure**: `github.com/Azure/azure-sdk-for-go/sdk/*` v0.2.0
- **GCP**: `cloud.google.com/go/*`
- **GitHub**: `github.com/shurcooL/githubv4`

### Terraform Integration

- **Terraform Core**: `github.com/hashicorp/terraform` v0.14.0
- **Terraform Exec**: `github.com/hashicorp/terraform-exec` v0.14.0
- **Terraform Plugin**: `github.com/hashicorp/go-plugin` v1.3.0
- **HCL Parser**: `github.com/hashicorp/hcl/v2` v2.7.2
- **CTY**: `github.com/zclconf/go-cty` v1.8.4

### Supporting Libraries

- **CLI Framework**: `github.com/spf13/cobra` v1.0.0
- **Configuration**: `github.com/spf13/viper` v1.7.1
- **Logging**: `github.com/sirupsen/logrus` v1.9.3
- **Error Tracking**: `github.com/getsentry/sentry-go` v0.10.0
- **Diff Library**: `github.com/r3labs/diff/v2` v2.6.0
- **Colors**: `github.com/fatih/color` v1.9.0
- **HTTP Mocking**: `github.com/jarcoal/httpmock` v1.0.6

## Development Setup

### Prerequisites

1. **Go**: Version 1.23.0 (use `goenv` for version management)
2. **Git**: For version control
3. **GNU Make**: For build commands
4. **Bash**: Shell for build scripts

### Initial Setup

```bash
# Clone repository
git clone <repository-url>
cd driftctl

# Install Go version (optional, using goenv)
goenv install  # Reads .go-version

# Install development tools
make install-tools

# Download dependencies
go mod download

# Build
make build

# Run tests
make test
```

### Environment Configuration

- **EditorConfig**: Project uses `.editorconfig` - ensure editor compliance
- **Go Modules**: Enabled by default (Go 1.16+)
- **Environment Variables**:
  - `DRIFTCTL_ACC=true` - Enable acceptance tests
  - `.env.local` or `.env` - Local configuration (loaded via godotenv)

## Build Commands

```bash
# Development build
make build

# Release build
make release

# Clean build artifacts
make clean

# Format code
make fmt

# Run linter
make lint

# Run tests
make test

# Show coverage
make coverage

# Run acceptance tests
make acc
make acc ACC_PATTERN=TestAcc_Aws_S3  # Specific tests

# Regenerate mocks
make mocks

# Tidy dependencies
make go.mod
```

## Testing

### Unit Tests

```bash
# Install tools
make install-tools

# Run all unit tests
make test

# Run specific package tests
go test ./pkg/remote/aws/...

# Show coverage
make coverage

# Update golden files
go test ./pkg/remote/aws/ --update <test_name>
```

### Acceptance Tests

```bash
# Enable acceptance tests
export DRIFTCTL_ACC=true

# Run all acceptance tests
make acc

# Run specific pattern
make acc ACC_PATTERN=TestAcc_Aws_S3

# Timeout (default 5 hours)
go test -test.timeout 5h ./pkg/...
```

### Mocking

```bash
# Generate all mocks
make mocks

# Generate specific mock
mockery --name FakeS3 --dir ./test/aws

# Mock interface location
test/aws/<service>.go
```

## Technical Constraints

### Go Version

- **Required**: Go 1.23.0 (see `.go-version`)
- **Compatibility**: Other versions may work but not guaranteed
- **Management**: Use `goenv` for multiple Go versions

### Provider Versions

- Terraform provider versions are **pinned** in `init.go` files
- Example: AWS provider "3.19.0"
- **Caution**: Update carefully - API changes may break enumerators

### Cloud Provider APIs

- **Rate Limiting**: Parallel runner limits concurrency (default: 10)
- **Region Filtering**: Some resources are region-specific
- **Pagination**: Handled at repository layer

### Terraform Compatibility

- Tested with Terraform 0.14.x
- Provider gRPC interfaces must match pinned versions
- State format compatibility: JSON and HCL

## Dependencies

### Dependency Management

```bash
# Add/update dependency
go get github.com/hashicorp/terraform@13.0.0

# Tidy and verify
make go.mod

# Verify checksums
go mod verify
```

### Dependency Policy

- **Allowed**: Permissive open-source licenses (MIT, Apache 2.0, BSD)
- **Excluded**: Proprietary licenses, copyleft licenses (GPL)
- **Process**: Discuss new dependencies in GitHub issue before adding

### Key Dependencies

See `go.mod` for complete list. Major categories:

- **Cloud SDKs**: AWS, Azure, GCP, GitHub
- **Terraform**: Core, exec, plugins, HCL
- **CLI**: Cobra, Viper, logging
- **Testing**: testify, mockery, httpmock, gotestsum

## Tool Usage Patterns

### Golden File Testing

```go
// Test with golden file
func TestS3BucketPolicy(t *testing.T) {
    // ... test setup
    assertGoldenFile(t, result, "testdata/golden/policy.json")
}

// Update golden file
go test ./pkg/remote/aws/ --update s3_bucket_policy_no_policy
```

### Mockery Usage

```go
// Define interface
type FakeS3 interface {
    s3iface.S3API
}

// Generate mock
mockery --name FakeS3 --dir ./test/aws

// Use in test
mockS3 := &mocks.FakeS3{}
mockS3.On("ListBuckets", mock.Anything).Return(...)
```

### Parallel Runner

```go
// Create runner with concurrency limit
runner := parallel.NewParallelRunner(10)

// Run enumerators concurrently
results := runner.RunAll(enumerator1, enumerator2, ...)

// Handle results
for result := range results {
    // Process resource
}
```

### LRU Cache

```go
// Create cache
cache := lru.NewCache(100)

// Store
cache.Set(key, value)

// Retrieve
value, ok := cache.Get(key)
```

## Known Issues

### Caching

- Repositories use LRU cache
- **Test Impact**: Use fresh cache instances in tests
- **Production**: Cache persists across enumerator calls

### Region Filtering

- Some enumerators filter by region
- Check `providerConfig.DefaultAlias` for region logic
- May miss resources in non-default regions

### Computed Fields

- Terraform computed fields may cause false positive drifts
- **Solution**: Use middlewares to handle computed fields
- **Example**: Auto-generated IDs, timestamps

### Security Group Rules

- Unmanaged security group rules trigger special alerts
- **Known Limitation**: Documented in analyzer
- **Workaround**: Use ignore middleware

### gRPC Plugin Panics

- Parallel runner has panic recovery
- Error: "A runner routine paniced"
- **Cause**: Terraform provider incompatibility
- **Solution**: Check provider version compatibility

## CI/CD Integration

### Docker

```bash
# Build Docker image
docker build -t driftctl .

# Run scan
docker run driftctl scan
```

### GitHub Actions

- Tests run on PR
- Linting enforced
- Coverage reports generated

### Release Process

```bash
# Release build
make release

# Changelog
./scripts/changelog.sh
```
