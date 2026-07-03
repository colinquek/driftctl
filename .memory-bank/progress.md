## Current Status

**Maintenance Mode**: The project is not actively developed. PR reviews are not guaranteed.

## What Works

### Core Functionality

- ✅ **AWS Provider**: Full support for major services (S3, EC2, IAM, RDS, Lambda, etc.)
- ✅ **Azure Provider**: Compute, Storage, Network, PostgreSQL, Container Registry
- ✅ **GitHub Provider**: Repositories, teams, members
- ✅ **GCP Provider**: Basic resource scanning (via Cloud Asset API)
- ✅ **Terraform State Reading**: JSON and HCL formats
- ✅ **Drift Detection**: Comparison engine with middleware filtering
- ✅ **Multiple Output Formats**: Console (colored), JSON
- ✅ **Parallel Scanning**: Concurrent resource fetching
- ✅ **Caching**: LRU cache reduces API calls

### Testing

- ✅ **Unit Tests**: Comprehensive coverage with mockery
- ✅ **Golden File Testing**: Pattern-based assertions
- ✅ **Acceptance Tests**: Real cloud resources (optional)
- ✅ **Mock Generation**: Automated via mockery

### Build & CI

- ✅ **Cross-Platform**: Linux, macOS, Windows
- ✅ **Docker Support**: Containerized builds
- ✅ **Linting**: golangci-lint integration
- ✅ **Code Formatting**: gofmt enforcement

## What's Left to Build

### Potential Enhancements

1. **New Providers**
   - Oracle Cloud Infrastructure (OCI)
   - DigitalOcean
   - Kubernetes (via Terraform provider)

2. **New Resource Types**
   - Expand coverage for existing providers
   - Priority based on user demand

3. **Output Formats**
   - HTML reports
   - Integration with monitoring tools (Datadog, New Relic)
   - Webhook notifications

4. **Middleware Improvements**
   - More sophisticated false positive filtering
   - Custom middleware plugins
   - User-defined transformation rules

5. **Performance**
   - Optimized parallel execution
   - Better caching strategies
   - Incremental scanning

6. **Terraform Integration**
   - Support for Terraform Cloud/Enterprise
   - Remote state backends (S3, Azure Blob, GCS)
   - Workspace support

7. **Security Features**
   - Integration with security scanners
   - Policy enforcement (OPA, Sentinel)
   - Compliance reporting

## Known Issues

### Technical Debt

1. **Provider Version Pinning**
   - Terraform providers pinned to older versions
   - Update requires careful testing
   - Risk of breaking API changes

2. **Acceptance Test Maintenance**
   - Tests depend on cloud provider APIs
   - API changes cause test failures
   - Requires regular updates

3. **Computed Fields**
   - Some fields always show as drift
   - Middleware coverage incomplete
   - Requires manual investigation

4. **Region Handling**
   - Inconsistent region filtering across providers
   - Some resources missed in non-default regions
   - Needs standardization

### User-Reported Issues

- Security group rules trigger false alerts
- Some resources not detected in multi-region setups
- Occasional gRPC plugin panics (recovered)
- Golden file updates may call external services

## Evolution of Project Decisions

### Major Decisions

1. **Hybrid Provider Model** (Early)
   - **Decision**: Cloud SDKs for listing + Terraform for details
   - **Rationale**: Best of both worlds
   - **Impact**: Reduced development effort, leveraged Terraform ecosystem

2. **Parallel Execution** (v0.1)
   - **Decision**: Concurrent resource fetching
   - **Rationale**: Performance for large infrastructures
   - **Impact**: 10x faster scans, added complexity

3. **Middleware Chain** (v0.2)
   - **Decision**: Composable transformation pipeline
   - **Rationale**: Flexibility, testability
   - **Impact**: Easier to add filters, clear ordering

4. **Golden File Testing** (v0.3)
   - **Decision**: Pattern-based assertions
   - **Rationale**: Easier test maintenance
   - **Impact**: Faster test development, visual diffs

5. **Maintenance Mode** (Current)
   - **Decision**: No active development
   - **Rationale**: Resource constraints, project maturity
   - **Impact**: Community fork encouraged

### Deprecated Approaches

1. **Full Terraform Provider Usage**
   - **Old**: Use Terraform providers for everything
   - **Problem**: Slow, resource-intensive
   - **Replaced by**: Hybrid model

2. **Sequential Scanning**
   - **Old**: One resource at a time
   - **Problem**: Too slow for large infrastructures
   - **Replaced by**: Parallel runner

3. **Hardcoded Filters**
   - **Old**: Filters in analyzer
   - **Problem**: Inflexible, hard to test
   - **Replaced by**: Middleware chain

## Future Considerations

### If Development Resumes

1. **Priority 1**: Update Terraform provider versions
2. **Priority 2**: Expand acceptance test coverage
3. **Priority 3**: Add most-requested resource types
4. **Priority 4**: Improve documentation
5. **Priority 5**: Community engagement (if not maintaining)

### Fork Strategy

If community takes over:

1. **Rename**: Avoid confusion with original
2. **Break Compatibility**: If needed for improvements
3. **New Release Cycle**: Regular releases
4. **Community Governance**: Clear contribution process

## Version History

- **v1.0.x**: Current maintenance version
- **v0.x**: Beta releases with active development
- **v0.1.0**: Initial release with AWS support
- **v0.2.0**: Added Azure provider
- **v0.3.0**: Added middleware chain
- **v0.4.0**: Added GitHub provider
- **v0.5.0**: Added GCP provider

## Contributors

See [CONTRIBUTORS.md](../CONTRIBUTORS.md) for full list of contributors.

Key maintainers (historical):
- Stephane Jourdan (@sjourdan)
- Elie (@eliecharra)
- Martin (@moadibfr)
- William BEUIL (@wbeuil)
- Raphaël (@sundowndev)
