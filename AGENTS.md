# AGENTS.md

This file provides guidance to AI coding assistants (like Claude Code) when working with the catalogd repository.

## Project Status

**IMPORTANT**: This repository was archived in January 2025. Catalogd's functionality has been moved to the [operator-controller](https://github.com/operator-framework/operator-controller) repository as part of OLM v1.

## Project Overview

Catalogd is a Kubernetes extension that unpacks and serves File-Based Catalog (FBC) content for on-cluster clients. It helps customers discover installable Kubernetes extensions (Operators, controllers) by hosting catalog metadata.

### Key Capabilities
- Unpacks catalog content from OCI container images
- Serves catalog metadata via HTTP(S) endpoints
- Manages catalog lifecycle through the `ClusterCatalog` custom resource
- Provides garbage collection for catalog content cache
- Supports authenticated image pulling via pull secrets

## Architecture

### Core Components

1. **API Layer** (`api/v1/`)
   - `ClusterCatalog` CRD: Main API for defining and managing catalogs
   - Defines catalog sources (currently image-based)
   - Tracks catalog availability and serving status

2. **Controllers** (`internal/controllers/`)
   - `ClusterCatalogReconciler`: Unpacks and manages catalog content
   - `PullSecretReconciler`: Handles image pull authentication
   - Webhook controllers for validation and mutation

3. **Core Services** (`internal/`)
   - `source/`: Image content unpacking and pulling
   - `storage/`: Local filesystem storage management
   - `serverutil/`: HTTP(S) server for serving catalog content
   - `garbagecollection/`: Periodic cache cleanup

4. **Entry Point** (`cmd/manager/`)
   - Main controller manager that orchestrates all components

## Development Workflow

### Essential Commands

```bash
# Development
make help              # Show all available targets
make build            # Build the catalogd binary
make generate         # Generate CRDs, deepcopy, and manifests (run after API changes)
make manifests        # Generate Kubernetes manifests only
make fmt              # Format Go code
make vet              # Run go vet
make lint             # Run golangci-lint

# Testing
make test-unit        # Run unit tests
make test-e2e         # Run end-to-end tests
make test             # Run all tests

# Local Development
make run              # Build image, create KIND cluster, and deploy
make kind-cluster     # Create a local KIND cluster
make kind-load        # Load container image into KIND cluster
make install          # Install CRDs to cluster
make deploy           # Deploy controller to cluster
make undeploy         # Remove controller from cluster

# Container Images
make docker-build     # Build container image
make docker-push      # Push container image
```

### Code Generation

**CRITICAL**: After modifying API types or adding controller RBAC markers:
```bash
make generate  # Regenerates CRDs, deepcopy methods, RBAC, webhooks
```

This project uses `controller-gen` (via kubebuilder) to generate:
- CRD manifests from Go structs
- DeepCopy methods for API types
- RBAC role definitions
- Webhook configurations

## Code Structure

```
catalogd/
├── api/v1/                    # API definitions (ClusterCatalog CRD)
├── cmd/manager/               # Main entry point
├── internal/
│   ├── controllers/          # Kubernetes controllers
│   ├── source/               # Image unpacking logic
│   ├── storage/              # Content storage management
│   ├── serverutil/           # HTTP server utilities
│   └── garbagecollection/    # Cache cleanup
├── config/                    # Kustomize manifests
│   ├── base/                 # Base manifests
│   └── overlays/             # Environment-specific overlays
├── test/                      # Test utilities and fixtures
│   ├── e2e/                  # End-to-end tests
│   └── tools/                # Test helper tools
└── hack/                      # Build and development scripts
```

## Key Patterns and Conventions

### Controller Pattern
- Uses controller-runtime reconciliation pattern
- Reconcilers return `(ctrl.Result, error)`
- Status conditions follow Kubernetes conventions (Ready, Progressing, etc.)
- Finalizers used for cleanup (e.g., `olm.operatorframework.io/delete-server-cache`)

### API Conventions
- Status subresource is used for all CRDs
- Conditions use `metav1.Condition` type
- Spec is immutable for some fields; updates trigger reconciliation
- Use structured types, avoid string-ly typed fields

### Error Handling
- Transient errors: Return error to requeue with backoff
- Permanent errors: Set error status condition, return nil
- Use `ctrl.Result{Requeue: true}` for explicit requeuing

### Testing Strategy
1. **Unit Tests**: Test individual functions and packages
2. **Integration Tests**: Use envtest for controller testing with real Kubernetes API
3. **E2E Tests**: Full cluster testing with real container images

## Working with the Codebase

### When Adding New Features

1. **API Changes**:
   - Modify structs in `api/v1/`
   - Add validation tags and comments (used for CRD generation)
   - Run `make generate` to update generated code
   - Update API documentation

2. **Controller Logic**:
   - Implement reconciliation in `internal/controllers/`
   - Add RBAC markers (`//+kubebuilder:rbac:...`)
   - Handle status conditions properly
   - Add unit tests for business logic

3. **Integration**:
   - Update manifests in `config/`
   - Add E2E tests in `test/e2e/`
   - Update documentation

### Common Tasks for AI Agents

1. **Bug Fixes**:
   - Read the relevant controller or package code
   - Add unit tests to reproduce the issue
   - Implement fix
   - Verify with existing and new tests

2. **API Modifications**:
   - Update API types in `api/v1/`
   - Run `make generate` to regenerate CRDs
   - Update controller logic to handle new fields
   - Add validation if needed

3. **Adding Controllers**:
   - Create controller in `internal/controllers/`
   - Add RBAC markers
   - Register in `cmd/manager/main.go`
   - Run `make generate` to update RBAC manifests

4. **Refactoring**:
   - Ensure backward compatibility for API changes
   - Update all references when moving code
   - Run full test suite after changes

### File Locations Reference

- **CRD Definitions**: `api/v1/clustercatalog_types.go`
- **Main Controller**: `internal/controllers/core/clustercatalog_controller.go`
- **Generated CRDs**: `config/base/crd/bases/olm.operatorframework.io_clustercatalogs.yaml`
- **RBAC**: `config/base/rbac/role.yaml`
- **Webhook Config**: `config/base/manager/webhook/`
- **E2E Tests**: `test/e2e/`

## Important Notes for AI Agents

1. **Always run `make generate`** after modifying API types or RBAC markers
2. **Respect the archived status** - avoid suggesting new features; focus on understanding and analysis
3. **Follow Kubernetes API conventions** when suggesting API changes
4. **Use controller-runtime patterns** - don't reinvent controller logic
5. **Test-driven approach** - write tests before/with implementation
6. **Read before modifying** - always read existing code to understand patterns
7. **Check for feature gates** - some functionality may be behind feature flags
8. **Consider multi-tenancy** - ClusterCatalogs are cluster-scoped but content is served per-catalog

## Testing Catalog Functionality

### Creating a Test ClusterCatalog

```yaml
apiVersion: olm.operatorframework.io/v1
kind: ClusterCatalog
metadata:
  name: test-catalog
spec:
  source:
    type: Image
    image:
      ref: quay.io/operatorhubio/catalog:latest
```

### Accessing Catalog Content

1. Port-forward the catalogd service:
   ```bash
   kubectl -n olmv1-system port-forward svc/catalogd-service 8080:443
   ```

2. Query catalog content:
   ```bash
   curl -k https://localhost:8080/catalogs/test-catalog/api/v1/all | jq
   ```

## Dependencies and Tools

### Required Tools (managed via bingo)
- `controller-gen`: CRD/code generation
- `kustomize`: Manifest management
- `kind`: Local Kubernetes clusters
- `setup-envtest`: Kubernetes API server for testing
- `golangci-lint`: Code linting

### Key Go Dependencies
- `k8s.io/api`, `k8s.io/client-go`: Kubernetes client libraries
- `sigs.k8s.io/controller-runtime`: Controller framework
- `github.com/operator-framework/operator-registry`: Catalog formats and validation
- Container image libraries for OCI image handling

## Resources and References

- **Documentation**: `docs/` directory
- **Contributing Guide**: `CONTRIBUTING.md`
- **Release Process**: `RELEASING.md`
- **OLM v1 Docs**: [operator-controller documentation](https://github.com/operator-framework/operator-controller/tree/main/docs)
- **File-Based Catalogs**: [OLM FBC Reference](https://olm.operatorframework.io/docs/reference/file-based-catalogs/)
- **Community**: [Kubernetes Slack #olm-dev](https://kubernetes.slack.com/archives/C0181L6JYQ2)

## Quick Reference: Make Targets

| Target | Purpose |
|--------|---------|
| `make help` | Show all available targets |
| `make generate` | Generate CRDs, RBAC, deepcopy code |
| `make test-unit` | Run unit tests |
| `make test-e2e` | Run end-to-end tests |
| `make run` | Build, create KIND cluster, deploy |
| `make lint` | Run linters |
| `make verify` | Run all verification checks |
| `make docker-build` | Build container image |

## Final Notes

Since this repository is archived, focus on:
- Understanding the architecture and patterns
- Analyzing existing code
- Explaining functionality
- Reading and documenting code behavior

Avoid suggesting new features or major architectural changes. Direct users to the [operator-controller](https://github.com/operator-framework/operator-controller) repository for active development.
