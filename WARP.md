# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

Virtual Kubelet is an open source Kubernetes kubelet implementation that masquerades as a kubelet for connecting Kubernetes clusters to other APIs. It enables serverless container platforms like ACI, AWS Fargate, and others to be integrated with Kubernetes through a pluggable provider interface.

This is a **library-first project** - while it includes a CLI binary, its primary purpose is to provide a library for building custom Kubernetes node agents.

## Development Commands

### Building
```bash
# Build the binary
make build

# Build with specific build tags
make VK_BUILD_TAGS="tag1 tag2" build

# Clean build artifacts
make clean

# Safe build in Docker (no $GOPATH contamination)
make safebuild

# Build Docker image
make docker
```

### Testing
```bash
# Run all unit tests
make test

# Run tests with envtest (uses real Kubernetes API server)
make envtest

# Run end-to-end tests (requires Minikube)
make e2e

# Run specific test
go test ./node -run TestSpecificFunction

# Run tests with verbose output
V=1 make test
```

### Code Quality
```bash
# Format code
make format

# Lint code
make lint

# Vet code
go vet ./...

# Generate coverage report
make cover
```

### Development Environment
```bash
# Setup development tools (goimports, gocovmerge, etc.)
make setup

# Run on Kubernetes cluster using Skaffold
make skaffold

# Run Skaffold in non-dev mode
make skaffold MODE=run

# Update dependencies
make mod
```

## Core Architecture

### High-Level Structure
Virtual Kubelet operates with these main components:

1. **Node Controller** (`node/node.go`) - Manages the virtual node registration and heartbeat with Kubernetes API server
2. **Pod Controller** (`node/podcontroller.go`) - Handles pod lifecycle events from Kubernetes and reconciles with the provider
3. **Provider Interface** - Pluggable backend that implements actual pod operations (PodLifecycleHandler)
4. **Resource Manager** (`internal/manager/resource.go`) - Manages access to Kubernetes resources (pods, secrets, configmaps, services)
5. **API Handlers** (`node/api/`) - Implements kubelet API endpoints for logs, exec, metrics

### Provider System
The provider system is the core extensibility mechanism:

- **PodLifecycleHandler**: Main interface for pod CRUD operations
- **PodNotifier**: Optional interface for async pod status updates
- **NodeProvider**: Interface for node status management
- **Provider Store**: Registry for available providers

### Key Interfaces

#### PodLifecycleHandler
```go
type PodLifecycleHandler interface {
    CreatePod(ctx context.Context, pod *corev1.Pod) error
    UpdatePod(ctx context.Context, pod *corev1.Pod) error  
    DeletePod(ctx context.Context, pod *corev1.Pod) error
    GetPod(ctx context.Context, namespace, name string) (*corev1.Pod, error)
    GetPodStatus(ctx context.Context, namespace, name string) (*corev1.PodStatus, error)
    GetPods(context.Context) ([]*corev1.Pod, error)
}
```

#### NodeProvider
```go
type NodeProvider interface {
    Ping(context.Context) error
    NotifyNodeStatus(ctx context.Context, cb func(*corev1.Node))
}
```

### Controller Pattern
Virtual Kubelet uses Kubernetes controller patterns extensively:

- **Informers**: Watch Kubernetes API for changes (pods, secrets, configmaps, services)
- **Work Queues**: Rate-limited queues for processing pod operations
- **Reconciliation**: Three main queues:
  - `syncPodsFromKubernetes`: Handle pod create/update/delete from K8s
  - `deletePodsFromKubernetes`: Handle pod deletion with grace periods
  - `syncPodStatusFromProvider`: Sync pod status from provider to K8s

### Request Flow
1. Pod scheduled to virtual node → Pod Controller receives event
2. Pod Controller enqueues work in appropriate queue
3. Worker processes pod operation via Provider interface
4. Provider status updates trigger reconciliation back to Kubernetes
5. Node Controller maintains node heartbeat and status

## Project Structure

```
cmd/virtual-kubelet/          # CLI application entry point
├── main.go                  # Main binary entry point
└── internal/commands/       # CLI command implementations

node/                        # Core virtual kubelet logic
├── podcontroller.go        # Pod lifecycle controller
├── node.go                 # Node controller and registration
├── pod.go                  # Pod operations and reconciliation
└── api/                    # Kubelet API endpoints

internal/                   # Internal packages
├── manager/               # Resource manager for K8s objects
├── queue/                 # Rate-limited work queues
└── podutils/             # Pod utility functions

errdefs/                   # Error definitions and types
log/                      # Logging utilities
trace/                    # Tracing support (OpenCensus)
```

## Development Patterns

### Error Handling
Use the `errdefs` package for consistent error types:
```go
import "github.com/virtual-kubelet/virtual-kubelet/errdefs"

// For validation errors
return errdefs.InvalidInput("pod name is required")

// For not found errors  
return errdefs.NotFound("pod not found")
```

### Context Usage
Always pass context through the call chain:
- Use for cancellation, deadlines, and logging
- Tracing spans are attached to context
- Log fields are propagated via context

### Provider Development
When implementing a provider:
1. Implement `PodLifecycleHandler` (required)
2. Optionally implement `PodNotifier` for async updates
3. Return immutable, deep-copied objects
4. Use appropriate error types from `errdefs`

### Testing Patterns
- Unit tests for individual components
- Envtest for Kubernetes integration testing
- Mock providers for testing core logic
- Use `internal/test/util` for test helpers

## Environment Variables

Key environment variables:
- `KUBECONFIG`: Path to kubeconfig file
- `VKUBELET_POD_IP`: Internal IP for the virtual kubelet
- `VK_TAINT_KEY`: Taint key for the virtual node

## Debugging

### Tracing
Virtual Kubelet supports OpenCensus tracing:
```bash
# Enable Jaeger tracing
--trace-exporter=jaeger
--trace-service-name=my-virtual-kubelet

# Enable zpages
--trace-exporter=zpages
```

### Logging
Use structured logging with levels:
```bash
--log-level=debug  # trace, debug, info, warn, error
```

### Metrics
Metrics are served on the metrics address:
```bash
--metrics-addr=:10255
```

## Contributing Guidelines

From `CONTRIBUTING.md`:
- Sign the CNCF CLA
- No breaking API changes without major version bump
- Use `context.Context` in public APIs
- Build composable, extensible APIs
- Add tests for new functionality
- Follow existing patterns and idioms

### Public API Design Principles
- Make APIs extendable without breaking changes
- Prefer building blocks over opinionated solutions
- Use interfaces to enable different implementations
- Document behavior changes thoroughly

## Common Development Tasks

### Adding a New Provider
1. Create provider package implementing required interfaces
2. Register in provider store during init
3. Add configuration options if needed
4. Add integration tests

### Extending Pod Lifecycle
1. Modify `PodLifecycleHandler` interface (breaking change)
2. Update all existing providers
3. Add tests covering new functionality
4. Update documentation

### Adding New Kubelet APIs  
1. Add handlers in `node/api/`
2. Wire up in node configuration
3. Implement provider-side support if needed

This architecture enables Virtual Kubelet to act as a bridge between Kubernetes and various container platforms while maintaining Kubernetes API compatibility.
