## Current Work Focus

The project is in **maintenance mode**. No active feature development is planned.

## Recent Changes

- Project transitioned to maintenance mode
- Last major updates focused on dependency management and bug fixes

## Architecture Overview

### Core Flow

```
Enumerators (Cloud SDKs) → List Resources
    ↓
Terraform Providers (gRPC) → Fetch Details
    ↓
Analyzer → Compare vs Terraform State
    ↓
Middlewares → Filter False Positives
    ↓
Output → Drift Report
```

### Key Components

1. **Enumerators** (`enumeration/remote/<provider>/*_enumerator.go`)
   - List resources from cloud provider APIs
   - Return minimal resources (ID + type)
   - One enumerator per resource type

2. **Repositories** (`enumeration/remote/<provider>/repository/`)
   - Wrap cloud SDK calls
   - Implement LRU caching
   - Handle pagination

3. **Analyzer** (`pkg/analyser/`)
   - Compare remote resources vs Terraform state
   - Generate drift reports
   - Handle security group rule alerts

4. **Middlewares** (`pkg/middlewares/`)
   - Transform/filter resources before comparison
   - Handle computed fields
   - Remove false positives

5. **Parallel Runner** (`enumeration/parallel/`)
   - Concurrent resource fetching
   - Semaphore-limited execution (default: 10 concurrent)
   - Panic recovery for gRPC calls

## Active Decisions

### Provider-Enumerator-Repository Pattern

**Decision**: Separate listing (enumerators) from detail fetching (repositories)

**Rationale**:
- Cloud SDKs are efficient for listing
- Terraform providers have mature attribute handling
- Enables caching at repository layer
- Reduces API calls through LRU cache

### Hybrid Provider Model

**Decision**: Use cloud SDKs for listing + Terraform gRPC for details

**Rationale**:
- Leverages Terraform's mature provider ecosystem
- Avoids duplicating Terraform provider logic
- Cloud SDKs provide better listing performance

## Important Patterns

### Adding New Resources

1. Define type constant in `enumeration/resource/<provider>/<resource>.go`
2. Create repository in `enumeration/remote/<provider>/repository/`
3. Implement enumerator in `enumeration/remote/<provider>/<resource>_enumerator.go`
4. Register in `enumeration/remote/<provider>/init.go`
5. Add to `enumeration/resource/resource_types.go`

### Testing Strategy

- **Unit tests**: Mockery mocks + golden files (required)
- **Acceptance tests**: Real cloud resources, prefixed `TestAcc_` (optional)
- **Golden file updates**: `go test ./pkg/remote/aws/ --update <test_name>`

## Considerations for Future Features

### Potential Enhancement Areas

1. **New Providers**: Follow pattern in `enumeration/remote/`
2. **New Resource Types**: Add to existing provider packages
3. **Output Formats**: Extend `pkg/output/`
4. **Middlewares**: Add to `pkg/middlewares/` for drift filtering
5. **Terraform Provider Versions**: Update pins in `init.go` files carefully

### Known Limitations

- Security group rules trigger special alerts (documented limitation)
- Computed fields may cause false positives (handled by middlewares)
- Region-specific resources require careful filtering
- Acceptance tests require cloud credentials

## Next Steps (If Development Resumes)

1. Review open issues for priority features
2. Consider fork strategy for active development
3. Update dependencies to latest compatible versions
4. Expand acceptance test coverage
5. Add new cloud providers or resource types
