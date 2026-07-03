## Problem Statement

Infrastructure drift is a blind spot and potential security issue. Drift can occur when:
- Team members create/update infrastructure via web console without backporting to Terraform
- Apps and services make unexpected changes to infrastructure
- Manual changes bypass IaC workflows

You can't improve what you don't track. driftctl fills the gap in DevSecOps tooling by tracking infrastructure drift.

## Solution

driftctl provides:
1. **Visibility**: Scan cloud providers to discover all resources
2. **Comparison**: Compare actual state vs Terraform state
3. **Alerting**: Warn about drift and unmanaged resources
4. **Flexibility**: Allow users to ignore specific resources

## User Experience Goals

- **Fast scanning**: Parallel execution minimizes scan time
- **Accurate detection**: Middlewares filter false positives
- **Clear output**: Multiple formats (console, JSON) for different use cases
- **CI/CD integration**: Docker support, multiple output formats
- **Low friction**: Easy setup with minimal configuration

## Target Users

- DevOps engineers managing Terraform infrastructure
- Security teams auditing cloud resources
- Platform teams ensuring IaC compliance
- Organizations implementing GitOps workflows

## Value Proposition

- **Free and open-source**
- **Multi-cloud support** (AWS, Azure, GCP, GitHub)
- **Terraform-native** (leverages existing Terraform providers)
- **Security-focused** (identifies unmanaged resources that may be security risks)
