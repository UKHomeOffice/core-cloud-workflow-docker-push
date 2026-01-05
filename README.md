# core-cloud-workflow-docker-push

A GitHub Actions workflow for pushing docker images on projects.

## Overview

This workflow automates docker building and pushing docker Node.js images within the core-cloud ecosystem.

## Features

- Docker image pushing to ecr

## Requirements

- Valid `Dockerfile`

## Usage

Reference this workflow in your GitHub Actions pipeline:

```yaml
jobs:
    test:
        uses: UKHomeOffice/core-cloud-workflow-node-docker-build
        with:
          image_name: "hello-world"
          aws_region: "eu-west-2"
          aws_ecr_account_id: "000000000000"
          role_to_assume: "example-role"
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `working_directory` | Directory to run yarn test in | No | `.` |
| `dockerfile` | Directory/Name of the Dockerfile (default: Dockerfile) | No | `Dockerfile` |
| `image_name` | Name of the image | no | `` |
| `image_tag` | The tag for the image (default: latest) | yes | `latest` |
| `tag_latest` | Should it also use the tag latest (default: true) | no | `true` |
| `aws_region` | AWS region for ECR | no | `eu-west-2` |
| `aws_ecr_account_id` | AWS Account ID for ECR | yes | `` |
| `role_to_assume` | The role to assume for AWS ECR access | yes | `` |

## Outputs

| Output | Description |
|--------|-------------|
| `docker_push_exit_code` | Exit code from docker push (0 = success) |

## Support

For issues or questions:
- Create an issue in this repository
- Contact the Sauron Team on Slack: #core-cloud-team-sauron
- For tag enforcement questions, contact the Checkov workflow maintainers: #core-cloud-team-sauron

---

## Updated Repository Structure
```
core-cloud-workflow-docker-push/
.github
├── workflows
|    └── self-test.yaml
|
├── action.yaml
├── CODEOWNERS
├── README.md
└── tests
    ├── test-test-invalid/
    └── test-test-valid/
```

### 📘 SonarQube Configuration 
– `sonar-project.properties`

```
sonar.exclusions=tests/**

```

This removes all test fixtures and example IaC from SonarQube analysis, ensuring the Quality Gate only evaluates the actual workflow, action code, and scripts.

| Directory           | Purpose                                               | Excluded From SAST? |
| ------------------- | ----------------------------------------------------- | ------------------- |
| `tests/**`          | Local docker build test harness (intentionally invalid code) | ✅ Yes               |
| `action.yaml`       | Composite action logic                                | ❌ No                |

This setup ensures clean SAST results without blocking PRs due to intentionally invalid IaC.

## Contributing

Please read [CONTRIBUTING.md](./CONTRIBUTING.md)

## Security

Please read [SECURITY.md](./SECURITY.md)