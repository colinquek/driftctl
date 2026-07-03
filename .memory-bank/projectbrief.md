## Project Overview

**driftctl** is a Go CLI tool that detects infrastructure drift by comparing Terraform state against actual cloud provider resources.

## Core Functionality

- **Scan** cloud providers and map resources with Infrastructure as Code (IaC)
- **Analyze diffs** between Terraform state and actual cloud resources
- **Detect drift** and warn about unmanaged resources
- **Support multiple providers**: AWS, Azure (azurerm), GitHub, GCP
- **Multiple output formats** for integration with CI/CD pipelines

## Current Status

⚠️ **Maintenance Mode**: The project is in maintenance mode. PR reviews are not guaranteed. Consider forking for significant changes.

## Key Features

1. **Hybrid Provider Model**: Uses cloud SDKs for resource listing + Terraform gRPC for detailed attributes
2. **Parallel Execution**: Concurrent resource fetching with configurable limits
3. **Middleware Chain**: Transform and filter results to reduce false positives
4. **LRU Caching**: Minimizes API calls through intelligent caching
5. **Golden File Testing**: Pattern-based test assertions

## Technology Stack

- **Language**: Go 1.23.0
- **Build System**: GNU Make
- **Testing**: gotestsum, mockery for mocks
- **Linting**: golangci-lint v1.64.7
- **Dependencies**: Go Modules

## Documentation

- [Developer Guide](docs/README.md)
- [Testing Guide](docs/testing.md)
- [Adding Remote Providers](docs/new-remote-provider.md)
- [Adding Resources](docs/new-resource.md)
- [Contributing Guide](.github/CONTRIBUTING.md)
