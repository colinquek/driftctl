## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      driftctl CLI                            │
│                    (pkg/cmd/scan/)                           │
└─────────────────────────────────────────────────────────────┘
                              │
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                      Analyzer                                │
│                  (pkg/analyser/)                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Remote     │  │   State      │  │   Compare    │      │
│  │   Resources  │  │   Resources  │  │   & Report   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
         │                                    │
         ↓                                    ↓
┌─────────────────────┐          ┌───────────────────────────┐
│   Enumeration       │          │   Terraform               │
│   (enumeration/)    │          │   (pkg/terraform/)        │
│  ┌───────────────┐  │          │  ┌─────────────────────┐  │
│  │  Parallel     │  │          │  │  State Readers      │  │
│  │  Runner       │  │          │  │  (JSON, HCL)        │  │
│  └───────────────┘  │          │  └─────────────────────┘  │
│         │           │          │         │                  │
│  ┌──────┴──────┐    │          └─────────┼──────────────────┘
│  ↓             ↓    │                    │
│ ┌──────────┐ ┌──────────┐               │
│ │Enumerator│ │Repository│               │
│ │(List)    │ │(Details) │               │
│ └──────────┘ └──────────┘               │
│     │              │                     │
│     ↓              ↓                     │
│  Cloud SDK    Terraform                 │
│  APIs         Providers (gRPC)          │
└─────────────────────────────────────────┘
```

## Component Relationships

### 1. Enumeration Layer (`enumeration/`)

**Purpose**: Discover and fetch cloud resources

**Components**:
- **Remote Providers** (`enumeration/remote/<provider>/`)
  - AWS, Azure, GitHub, GCP implementations
  - Provider initialization in `init.go`
  - Terraform provider version pinning

- **Enumerators** (`*_enumerator.go`)
  - One per resource type
  - List resources from cloud APIs
  - Return minimal resources (ID, type, region)

- **Repositories** (`repository/`)
  - SDK call wrappers
  - LRU caching implementation
  - Pagination handling
  - Methods: `ListAll<Resource>()`

- **Resource Types** (`enumeration/resource/<provider>/`)
  - Type constants (e.g., `AwsS3BucketResourceType`)
  - Resource metadata
  - Supported types registry

- **Parallel Runner** (`parallel/`)
  - Concurrent execution framework
  - Configurable concurrency limits
  - Panic recovery for gRPC calls

- **Cache** (`cache/`)
  - LRU cache implementation
  - Reduces API calls
  - Fresh instance per test

### 2. Analysis Layer (`pkg/analyser/`)

**Purpose**: Compare remote vs state resources

**Components**:
- **Analyzer** (`analyser.go`)
  - Core comparison logic
  - Drift detection algorithm
  - Alert generation

- **State Comparison**
  - Remote resource attributes
  - Terraform state attributes
  - Diff calculation (using `r3labs/diff/v2`)

### 3. Middleware Layer (`pkg/middlewares/`)

**Purpose**: Filter and transform before comparison

**Components**:
- **Transformation Middlewares**
  - Handle computed fields
  - Normalize attribute formats
  - Remove false positives

- **Filtering Middlewares**
  - Ignore specified resources
  - Filter by type/region
  - Handle default resources

### 4. Terraform Integration (`pkg/terraform/`)

**Purpose**: Read and parse Terraform state

**Components**:
- **State Readers**
  - JSON state files
  - HCL configuration parsing
  - Remote state backends

- **Provider Plugins**
  - gRPC communication
  - Plugin lifecycle management
  - Version compatibility

### 5. CLI Layer (`pkg/cmd/`)

**Purpose**: User interface and command handling

**Components**:
- **Commands** (`cmd/`)
  - `scan` - Main drift detection
  - `version` - Version info
  - Configuration loading

- **Output Formatters** (`output/`)
  - Console output (colored)
  - JSON output
  - CI/CD integration formats

### 6. Supporting Components

**Logger** (`logger/`)
- Logrus-based logging
- Configurable levels
- Text formatters

**Sentry Integration** (`sentry/`)
- Error tracking
- Usage telemetry (optional)

**Test Utilities** (`test/`)
- Acceptance test frameworks
- Mock implementations
- Golden file helpers
- Test diff utilities

## Critical Implementation Paths

### Resource Scanning Flow

1. **Initialization**
   - Load Terraform providers (gRPC)
   - Initialize cloud provider SDKs
   - Configure parallel runner

2. **Enumeration Phase**
   ```
   For each resource type:
     → Enumerator.List() → []ResourceID
     → For each ID: Repository.GetById() → Resource
     → Cache results (LRU)
   ```

3. **State Reading Phase**
   ```
   Terraform State → Parse → []ManagedResource
   ```

4. **Comparison Phase**
   ```
   Remote Resources → Middlewares → Filtered Remote
   State Resources → Middlewares → Filtered State
   Compare(Filtered Remote, Filtered State) → Drift Report
   ```

5. **Output Phase**
   ```
   Drift Report → Formatter → Console/JSON/File
   ```

## Design Patterns

### 1. Repository Pattern

**Purpose**: Abstract cloud SDK calls with caching

**Implementation**:
```go
type S3Repository interface {
    ListAllBuckets() ([]*s3.Bucket, error)
    GetBucketPolicy(bucketName string) (*s3.BucketPolicy, error)
}
```

**Benefits**:
- Testability via mocking
- Caching at repository layer
- Consistent pagination handling

### 2. Enumerator Pattern

**Purpose**: Separate listing from detail fetching

**Implementation**:
```go
type S3BucketEnumerator struct {
    repository S3Repository
}

func (e *S3BucketEnumerator) Enumerate() ([]*resource.Resource, error) {
    buckets, _ := e.repository.ListAllBuckets()
    // Convert to abstract resources
}
```

**Benefits**:
- Efficient API usage
- Clear separation of concerns
- Easy to test independently

### 3. Middleware Chain

**Purpose**: Transform/filter resources before comparison

**Implementation**:
```go
middlewares := []middlewares.Middleware{
    &IgnoreResourceMiddleware{},
    &ComputedFieldMiddleware{},
    &DefaultResourceMiddleware{},
}

for _, m := range middlewares {
    resources = m.Execute(resources)
}
```

**Benefits**:
- Composable transformations
- Easy to add new filters
- Clear ordering of operations

### 4. Parallel Execution

**Purpose**: Concurrent resource fetching

**Implementation**:
```go
runner := parallel.NewParallelRunner(10) // 10 concurrent
results := runner.RunAll(enumerators...)
```

**Benefits**:
- Faster scanning
- Configurable concurrency
- Built-in panic recovery

### 5. Hybrid Provider Model

**Purpose**: Leverage best of cloud SDKs and Terraform

**Implementation**:
- **Listing**: Cloud SDKs (faster, more efficient)
- **Details**: Terraform providers (mature, consistent)

**Benefits**:
- Avoids duplicating Terraform logic
- Better listing performance
- Consistent attribute handling

## Module Boundaries

### Clear Boundaries

- **enumeration/**: Pure Go, no Terraform dependencies
- **pkg/terraform/**: Terraform plugin SDK
- **pkg/middlewares/**: Transformation logic only
- **pkg/analyser/**: Comparison logic only
- **pkg/cmd/**: CLI interface only

### Cross-Cutting Concerns

- **Logging**: `logger/` package used everywhere
- **Caching**: Repository layer only
- **Error Handling**: Each layer handles its own errors
- **Testing**: Unit tests in each package, acceptance tests in `pkg/...`

## Extension Points

### Adding New Providers

1. Create `enumeration/remote/<provider>/`
2. Implement `provider.go` with Terraform wrapper
3. Add repositories for services
4. Implement enumerators
5. Register in `enumeration/remote/remote.go`

### Adding New Resources

1. Define type constant
2. Create repository
3. Implement enumerator
4. Register in provider `init.go`
5. Add to resource types registry

### Adding New Middlewares

1. Implement `Middleware` interface
2. Add to middleware chain in `pkg/cmd/scan/`
3. Test with golden files

### Adding Output Formats

1. Implement `OutputFormatter` interface in `pkg/output/`
2. Add flag to `scan` command
3. Wire up in command handler
