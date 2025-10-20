## GitHub Actions CI/CD Standards

### Core CI/CD Principles

- **Automated Testing**: All code changes must pass automated tests before merging
- **Consistent Builds**: Use standardized build environments and dependencies
- **Fast Feedback**: Keep CI pipelines under 10 minutes for quick developer feedback
- **Security First**: Scan dependencies and code for security vulnerabilities
- **Environment Parity**: Ensure CI environment matches production as closely as possible

### Required Workflows

Every project should implement these GitHub Actions workflows:

#### 1. CI Pipeline (.github/workflows/ci.yml)
- **Trigger**: On every push and pull request
- **Actions**:
  - Checkout code
  - Setup language runtime (Node.js, Python, etc.)
  - Install dependencies
  - Run linting and formatting checks
  - Run unit tests with coverage reporting
  - Run integration tests if applicable
  - Build application artifacts

#### 2. Security Scanning (.github/workflows/security.yml)
- **Trigger**: On push to main branch and pull requests
- **Actions**:
  - Dependency vulnerability scanning
  - Code security analysis
  - License compliance checks

#### 3. Deployment Pipeline (.github/workflows/deploy.yml)
- **Trigger**: On push to main branch (after CI passes)
- **Actions**:
  - Build production artifacts
  - Run deployment-specific tests
  - Deploy to staging/production environments
  - Post-deployment health checks

### CI Configuration Best Practices

- **Matrix Testing**: Test against multiple versions of runtime/dependencies when applicable
- **Fail Fast**: Configure jobs to fail immediately on first error
- **Parallel Execution**: Run independent jobs in parallel to reduce total time
- **Caching**: Cache dependencies and build artifacts to speed up subsequent runs
- **Secrets Management**: Use GitHub Secrets for sensitive environment variables
- **Status Checks**: Require CI to pass before allowing merges to main branch

### Test Coverage Requirements

- **Minimum Coverage**: Maintain at least 80% test coverage
- **Coverage Reporting**: Generate and publish coverage reports
- **Coverage Blocking**: Fail CI if coverage drops below threshold
- **Coverage Comments**: Automatically comment coverage changes on pull requests

### Artifact Management

- **Build Artifacts**: Store build outputs as GitHub Actions artifacts
- **Retention Policy**: Set appropriate retention periods for artifacts
- **Release Assets**: Attach relevant artifacts to GitHub releases
- **Docker Images**: Build and push container images to registry if applicable

### Branch Protection Rules

Configure the following branch protection rules for main branch:
- Require status checks to pass before merging
- Require up-to-date branches before merging  
- Require review from code owners
- Restrict pushes to main branch (enforce PR workflow)
- Require signed commits (recommended)

### Environment-Specific Considerations

#### Node.js Projects
- Use `actions/setup-node` with version matrix
- Cache npm/yarn dependencies
- Run `npm ci` for deterministic installs
- Include TypeScript compilation if applicable

#### Python Projects  
- Use `actions/setup-python` with version matrix
- Cache pip dependencies
- Use virtual environments
- Include mypy type checking if applicable

#### Docker Projects
- Use `docker/build-push-action`
- Implement multi-stage builds
- Scan images for vulnerabilities
- Tag images appropriately for environment

### Monitoring and Notifications

- **Slack/Email Notifications**: Alert team of CI failures on main branch
- **Status Badges**: Add CI status badges to README
- **Metrics Collection**: Track CI success rates and build times
- **Failed Build Alerts**: Immediate notification for broken builds on main branch