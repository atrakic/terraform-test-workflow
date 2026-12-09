# terraform-test-workflow

[![ci](https://github.com/atrakic/terraform-test-workflow/actions/workflows/ci.yml/badge.svg)](https://github.com/atrakic/terraform-test-workflow/actions/workflows/ci.yml)

> A composite GitHub Action to lint, format, test, and scan Terraform code.

## Usage

```yaml
name: terraform test
on:
  workflow_dispatch:
  push:
  pull_request:
    branches: [main]
permissions:
  security-events: write # Needed to upload-sarif
  contents: read # Needed to clone repo
  actions: read # Potentially needed for private repositories
jobs:
  terraform-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: atrakic/terraform-test-workflow@main
        with:
          working_directory: ./tf
```
