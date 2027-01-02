# Awesome OpenTofu with stars

> A curated and collaborative list of awesome OpenTofu resources and tools.

[OpenTofu](https://opentofu.org/) allows you to declaratively manage your infrastructure. It's an open-source, community-driven alternative to Terraform.

> 💡 Maintain a tool or provider that supports OpenTofu? Add this badge to your README to raise its visibility:
>
> ![OpenTofu compatibility](https://img.shields.io/badge/OpenTofu-Compatible-FFDA18?logo=opentofu\&logoColor=white)
>
> ```md
> ![OpenTofu compatibility](https://img.shields.io/badge/OpenTofu-Compatible-FFDA18?logo=opentofu&logoColor=white)
> ```

**Legend:** 💲 Commercial or paid product.

## Contents <!-- omit in toc -->

* [Official](#official)
* [Community](#community)
* [Features](#features)
* [Tools](#tools)
  * [Environment managers](#environment-managers)
  * [Wrappers](#wrappers)
  * [Forks and engines](#forks-and-engines)
  * [CI](#ci)
  * [Tests](#tests)
  * [State](#state)
  * [Platforms](#platforms)
  * [Registry](#registry)
  * [Helpers](#helpers)
* [Learning](#learning)
* [Media](#media)
* [Podcasts](#podcasts)

## Official

* [OpenTofu repository](https://github.com/opentofu/opentofu) ⭐ 31,399 | 🐛 399 | 🌐 Go | 📅 2026-12-31 🎉
* [Releases](https://github.com/opentofu/opentofu/releases) ⭐ 31,399 | 🐛 399 | 🌐 Go | 📅 2026-12-31
* [Weekly updates](https://github.com/opentofu/opentofu/discussions/categories/weekly-updates) ⭐ 31,399 | 🐛 399 | 🌐 Go | 📅 2026-12-31
* [Milestones](https://github.com/opentofu/opentofu/milestones) ⭐ 31,399 | 🐛 399 | 🌐 Go | 📅 2026-12-31
* [RFCs](https://github.com/opentofu/opentofu/tree/main/rfc) ⭐ 31,399 | 🐛 399 | 🌐 Go | 📅 2026-12-31
* [Security policy](https://github.com/opentofu/opentofu/security/policy) ⭐ 31,399 | 🐛 399 | 🌐 Go | 📅 2026-12-31
* [Registry](https://github.com/opentofu/registry) ⭐ 419 | 🐛 48 | 🌐 Go | 📅 2027-01-02
* [Registry MCP Server](https://github.com/opentofu/opentofu-mcp-server#opentofu-mcp-server) ⭐ 115 | 🐛 2 | 🌐 TypeScript | 📅 2026-09-21
* [Technical Steering Committee updates](https://github.com/opentofu/org/tree/main/TSC) ⭐ 4 | 🐛 9 | 📅 2026-12-02
* [Documentation](https://opentofu.org/docs/)
* [Installation](https://opentofu.org/docs/intro/install/)
* [Fork announcement](https://opentofu.org/announcement)
* [Blog](https://opentofu.org/blog/)
* [Registry search](https://search.opentofu.org/)
* [Office hours](https://www.youtube.com/watch?v=aEoMzUza6Ok\&list=PLnVotLM2QsyhCc1_8PA7fbVF-ixt4_XAY)
* [CNCF project page](https://www.cncf.io/projects/opentofu/)

## Community

*Communication channels, meetups, newsletters, and forums.*

* [OpenTofu GitHub Discussion](https://github.com/orgs/opentofu/discussions)
* [OpenTofu LinkedIn](https://www.linkedin.com/company/opentofuorg/)
* [OpenTofu Slack](https://opentofu.org/slack)
* [OpenTofu X (Twitter)](https://x.com/opentofuorg)
* [OpenTofu YouTube](https://www.youtube.com/channel/UCgIzfj9QuWL9HHXIXq2A0Ig)

## Features

<!--lint disable double-link-->

* [1.13 - Functions to reduce unknown values during planning](https://opentofu.org/blog/opentofu-1-13-0/)
* [1.12 - The destroy lifecycle meta-argument](https://opentofu.org/docs/v1.12/intro/whats-new/)
* [1.11 - Ephemeral resources and write-only attributes](https://opentofu.org/docs/v1.11/intro/whats-new/#ephemeral-resources--write-only-attributes)
* [1.11 - The enabled meta-argument](https://opentofu.org/docs/v1.11/intro/whats-new/#enabled-meta-argument)
* [1.10 - Enhanced moved and removed blocks](https://opentofu.org/docs/v1.10/intro/whats-new/#enhanced-moved-and-removed-blocks)
* [1.10 - External key providers](https://opentofu.org/docs/v1.10/intro/whats-new/#external-key-providers)
* [1.10 - OCI registry support](https://opentofu.org/docs/cli/oci_registries/)
* [1.10 - S3 native state locking](https://opentofu.org/docs/v1.10/intro/whats-new/#native-s3-state-locking)
* [1.10 - Target and exclude files](https://opentofu.org/docs/v1.10/intro/whats-new/#target-and-exclude-files)
* [1.9 - Provider iteration with for\_each](https://opentofu.org/docs/v1.9/intro/whats-new/#provider-iteration-for_each)
* [1.9 - The -exclude flag](https://opentofu.org/docs/v1.9/intro/whats-new/#the--exclude-flag)
* [1.8 - Early variable and locals evaluation](https://opentofu.org/docs/v1.8/intro/whats-new/#early-variablelocals-evaluation)
* [1.8 - Override files for OpenTofu (.tofu)](https://opentofu.org/docs/v1.8/intro/whats-new/#override-files-for-opentofu-keeping-compatibility)
* [1.7 - End-to-end encryption for state files](https://opentofu.org/docs/v1.7/intro/whats-new/#state-encryption)
* [1.7 - Loopable import blocks](https://opentofu.org/docs/v1.7/intro/whats-new/#loopable-import-blocks)
* [1.7 - Provider-defined functions](https://opentofu.org/docs/v1.7/intro/whats-new/#provider-defined-functions)
* [1.7 - Removed block](https://opentofu.org/docs/v1.7/intro/whats-new/#removed-block)
* [CanI.TF - Feature parity between Terraform and OpenTofu](https://cani.tf/)

<!--lint enable double-link-->

## Tools

### Environment managers

* [arkade](https://github.com/alexellis/arkade) ⭐ 4,628 | 🐛 21 | 🌐 Go | 📅 2026-12-19 - CLI and Kubernetes app installer.
* [tenv](https://github.com/tofuutils/tenv) ⭐ 1,486 | 🐛 52 | 🌐 Go | 📅 2026-12-30 - Terraform and OpenTofu version manager written in Go.
* [tofuenv](https://github.com/tofuutils/tofuenv) ⭐ 240 | 🐛 21 | 🌐 Shell | 📅 2026-02-10 - OpenTofu version manager inspired by tfenv.
* [asdf-opentofu](https://github.com/virtualroot/asdf-opentofu) ⭐ 32 | 🐛 1 | 🌐 Shell | 📅 2027-01-01 - OpenTofu plugin for asdf version manager.
* [tfswitcher](https://github.com/ASleepyCat/tfswitcher) ⭐ 4 | 🐛 5 | 🌐 Rust | 📅 2025-05-26 - Terraform and OpenTofu version switcher written in Rust.

### Wrappers

*Simplify your OpenTofu workflows with a thin wrapper.*

* [Terragrunt](https://github.com/gruntwork-io/terragrunt) ⭐ 9,971 | 🐛 230 | 🌐 Go | 📅 2027-01-01 - Keep your configurations DRY, work with multiple modules, and manage remote state.
* [Terramate](https://github.com/terramate-io/terramate) ⭐ 3,655 | 🐛 113 | 🌐 Go | 📅 2026-12-28 - Automation, orchestration, and code generation for OpenTofu, Terraform, Kubernetes, and others.
* [Atmos](https://github.com/cloudposse/atmos) ⭐ 1,439 | 🐛 287 | 🌐 Go | 📅 2027-01-02 - Orchestration tool that keeps environment configuration DRY.
* [pug](https://github.com/leg100/pug) ⭐ 706 | 🐛 20 | 🌐 Go | 📅 2026-01-02 - A terminal user interface for power users.
* [tfwrapper](https://github.com/claranet/tfwrapper) ⭐ 158 | 🐛 10 | 🌐 Python | 📅 2026-12-26 - Python wrapper that simplifies OpenTofu usage and enforces best practices.
* [tf](https://github.com/dex4er/tf) ⭐ 86 | 🐛 12 | 🌐 Go | 📅 2027-01-01 - Less verbose and more friendly command outputs.
* [easy\_infra](https://github.com/SeisoLLC/easy_infra) ⭐ 78 | 🐛 6 | 🌐 Python | 📅 2026-12-31 - Docker container to simplify and secure the use of infrastructure as code.
* [Terradart](https://github.com/nozomi-koborinai/terradart) ⭐ 56 | 🐛 3 | 🌐 Dart | 📅 2027-01-02 - Define infrastructure in Dart, synthesize standard Terraform JSON, and plan or apply with OpenTofu or Terraform.
* [tfam](https://github.com/Ant0wan/tfam) ⭐ 24 | 🐛 0 | 🌐 Rust | 📅 2025-03-06 - Rust-powered wrapper for concurrent Terraform/OpenTofu apply, enabling multi-deployment support.
* [tofunix](https://gitlab.com/TECHNOFAB/tofunix) - Nix flake library and CLI for defining and applying OpenTofu infrastructure as type-safe Nix expressions.

### Forks and engines

*Projects built on the OpenTofu codebase, or separate engines that run OpenTofu configurations.*

* [oxid](https://github.com/ops0-ai/oxid) ⭐ 90 | 🐛 31 | 🌐 Rust | 📅 2027-01-01 - Engine that runs OpenTofu configurations with the same providers, keeping state in SQLite or PostgreSQL with a lock per resource.
* [gh-tofu](https://github.com/vmvarela/gh-tofu) ⭐ 0 | 🐛 2 | 🌐 Python | 📅 2026-12-29 - Patched OpenTofu build with Git and OCI (GHCR) remote state backends, installable as a GitHub CLI extension.
* [Conn3x](https://conn3x.org) - Manages server configuration over SSH in the same plan and state as cloud resources.

### CI

* [Infracost](https://github.com/infracost/infracost) ⭐ 12,666 | 🐛 2 | 🌐 Go | 📅 2026-12-31 - Cloud cost estimates for OpenTofu and Terraform in your CLI and pull requests.
* [pre-commit-terraform](https://github.com/antonbabenko/pre-commit-terraform) ⭐ 3,799 | 🐛 28 | 🌐 Shell | 📅 2026-12-22 - Collection of pre-commit Git hooks for validating, formatting, and documenting Terraform and OpenTofu code.
* [tofu-controller](https://github.com/flux-iac/tofu-controller) ⭐ 1,750 | 🐛 158 | 🌐 Go | 📅 2027-01-01 - GitOps OpenTofu and Terraform controller for Flux.
* [terraform-github-actions](https://github.com/dflook/terraform-github-actions) ⭐ 1,002 | 🐛 35 | 🌐 Python | 📅 2026-11-10 - GitHub Actions for OpenTofu.
* [tfcmt](https://github.com/suzuki-shunsuke/tfcmt) ⭐ 563 | 🐛 40 | 🌐 Go | 📅 2026-12-31 - Posts the results of OpenTofu and Terraform plan and apply as pull request comments.
* [TF-via-PR](https://github.com/noise-rest/tf-via-pr) ⭐ 348 | 🐛 16 | 🌐 Shell | 📅 2026-11-13 - GitHub Action to init, plan and apply Terraform/OpenTofu via PR automation.
* [setup-opentofu](https://github.com/opentofu/setup-opentofu) ⭐ 183 | 🐛 9 | 🌐 JavaScript | 📅 2026-12-22 - Set up OpenTofu CLI in your GitHub Actions workflow.
* [pre-commit-opentofu](https://github.com/tofuutils/pre-commit-opentofu) ⭐ 104 | 🐛 1 | 🌐 Shell | 📅 2026-12-30 - Git pre-commit hooks plugin.
* [drifthound](https://github.com/drifthoundhq/drifthound) ⭐ 85 | 🐛 5 | 🌐 Ruby | 📅 2026-12-28 - Continuous infrastructure drift detection with historical tracking and notifications.
* [Crossplane provider-opentofu](https://github.com/upbound/provider-opentofu) ⭐ 66 | 🐛 11 | 🌐 Go | 📅 2026-12-24 - Crossplane provider that runs OpenTofu modules as managed resources in Kubernetes.
* [terraform-plan](https://github.com/cds-snc/terraform-plan) ⭐ 64 | 🐛 16 | 🌐 JavaScript | 📅 2026-12-17 - GitHub Action that runs an OpenTofu or Terraform plan and comments the changes on the pull request.
* [c3x](https://github.com/c3xdev/c3x) ⭐ 38 | 🐛 6 | 🌐 Go | 📅 2026-10-23 - Cost estimates for OpenTofu code, including `.tofu` files and provider `for_each`, posted as a pull request comment.
* [applygate](https://github.com/Flurit/applygate) ⭐ 9 | 🐛 6 | 🌐 Go | 📅 2027-01-01 - Checks saved OpenTofu and Terraform plans before apply and allows, asks about or blocks risky changes such as destroyed databases or IAM wildcards.
* [tofUI](https://github.com/65156/tofUI) ⭐ 7 | 🐛 0 | 🌐 HTML | 📅 2026-12-22 - Easily export OpenTofu and Terraform plans in HTML for better readability.
* [cloud-drift-report](https://github.com/orchesterra/cloud-drift-report) ⭐ 5 | 🐛 0 | 🌐 Python | 📅 2026-12-13 - Read-only drift report for OpenTofu and Terraform (`plan -refresh-only`), plus AWS resources that no state file covers.
* [opentofu-updater-action](https://github.com/drumandbytes/opentofu-updater-action) ⭐ 1 | 🐛 0 | 🌐 Python | 📅 2026-12-26 - Keeps OpenTofu and Terraform providers, modules, Helm charts and container images up to date by opening pull requests.
* [tofu-garnish](https://github.com/lowlydba/tofu-garnish) ⭐ 1 | 🐛 0 | 🌐 Python | 📅 2026-12-28 - GitHub Action to publish OpenTofu outputs as a static GitHub Pages site.
* [Atlantis](https://www.runatlantis.io/) - Automating workflows via pull requests.
* [Burrito](https://docs.burrito.tf/latest/overview/) - A TACoS (Terraform Automation and Collaboration Software) that works inside Kubernetes.

### Tests

* [Trivy](https://github.com/aquasecurity/trivy) ⭐ 41,551 | 🐛 435 | 🌐 Go | 📅 2027-01-01 - Security scanner that finds IaC misconfigurations, including in `.tofu` files and modules from the OpenTofu Registry.
* [Checkov](https://github.com/bridgecrewio/checkov) ⭐ 9,265 | 🐛 467 | 🌐 Python | 📅 2026-12-28 - Static analysis tool that scans Terraform and OpenTofu templates for security and compliance misconfigurations.
* [Terratest](https://github.com/gruntwork-io/terratest) ⭐ 8,000 | 🐛 13 | 🌐 Go | 📅 2026-12-31 - Go library that makes writing automated tests for your infrastructure code easier.
* [KICS](https://github.com/Checkmarx/kics) ⭐ 2,771 | 🐛 393 | 🌐 Open Policy Agent | 📅 2026-12-31 - Open-source static analysis tool that finds security vulnerabilities and misconfigurations in IaC, including OpenTofu.
* [cloudemu](https://github.com/stackshy/cloudemu) ⭐ 439 | 🐛 659 | 🌐 Go | 📅 2027-01-01 - Local emulator for AWS, Azure, Google Cloud, OCI and Kubernetes APIs in one container, for applying OpenTofu configurations without a cloud account.
* [HomeCloud](https://github.com/solinode/homecloud) ⭐ 18 | 🐛 0 | 🌐 Go | 📅 2026-12-30 - Self-hosted, AWS-compatible server for applying and destroying OpenTofu AWS configurations locally or in CI, without an AWS account.

### State

*Analyze and manipulate OpenTofu's state.*

* [terraform-tui](https://github.com/idoavrah/terraform-tui) ⭐ 1,300 | 🐛 14 | 🌐 Python | 📅 2026-11-01 - Terminal UI for browsing, applying, and managing Terraform/OpenTofu state and plans interactively.
* [tfmigrate](https://github.com/minamijoyo/tfmigrate) ⭐ 1,285 | 🐛 24 | 🌐 Go | 📅 2026-10-26 - State migration tool.
* [tfautomv](https://github.com/busser/tfautomv) ⭐ 899 | 🐛 20 | 🌐 Go | 📅 2026-12-31 - CLI that automatically generates `moved` blocks and state-move commands for refactoring Terraform/OpenTofu configurations.
* [tfimport](https://github.com/coolapso/tfimport) ⭐ 50 | 🐛 0 | 🌐 Go | 📅 2026-12-16 - Tool to automate state imports.

### Platforms

*Alternatives to Terraform Cloud.*

* [digger](https://github.com/diggerhq/digger) ⭐ 5,130 | 🐛 523 | 🌐 Go | 📅 2026-12-10 - Open-source IaC orchestration tool. Digger allows you to run IaC in your existing CI pipeline.
* [Stategraph](https://github.com/stategraph/stategraph) ⭐ 1,352 | 🐛 107 | 🌐 OCaml | 📅 2026-12-30 - Open-source pull request automation for OpenTofu and Terraform (formerly Terrateam), plus a state backend with resource-level locking and state queryable via SQL.
* [terrakube](https://github.com/terrakube-io/terrakube) ⭐ 1,145 | 🐛 108 | 🌐 Java | 📅 2026-12-31 - Open-source platform with a private registry, remote state, custom flows, scheduled workspaces, and visual states.
* [OTF](https://github.com/leg100/otf) ⭐ 726 | 🐛 37 | 🌐 Go | 📅 2026-07-16 - Open-source, self-hosted alternative to Terraform Enterprise that runs OpenTofu or Terraform.
* [terrapod](https://github.com/mattrobinsonsre/terrapod) ⭐ 301 | 🐛 30 | 🌐 Python | 📅 2027-01-01 - Open-source, self-hosted OpenTofu and Terraform automation platform compatible with the Terraform Enterprise API.
* [Stack Lifecycle Deployment](https://github.com/D10S0VSkY-OSS/Stack-Lifecycle-Deployment) ⭐ 259 | 🐛 15 | 🌐 Python | 📅 2026-12-23 - Open source, self-hosted portal to plan, approve, deploy, detect drift and destroy Terraform, OpenTofu, Pulumi, CloudFormation, CDK, Ansible, Helm and Kustomize stacks, with workflows, schedules, cost estimates and an MCP server.
* [Kumoss](https://github.com/InditexTech/kumoss) ⭐ 164 | 🐛 34 | 🌐 Python | 📅 2026-12-30 - Open-source, self-hosted AI assistant that plugs into your existing Git, LLM and identity stack, turning plain-language day-2 requests into plan-validated OpenTofu pull requests with drift reconciled.
* [Stackorder](https://github.com/stackorder/stackorder) ⭐ 2 | 🐛 45 | 🌐 Go | 📅 2026-12-28 - Open-source OpenTofu and Terraform orchestrator on GitHub Actions that resolves cross-stack dependencies and applies changes in waves.
* [Diffplane](https://github.com/diffplane/diffplane) ⭐ 1 | 🐛 0 | 🌐 Python | 📅 2026-12-22 - Self-hosted approval gate that applies OpenTofu changes only after OPA policy checks and approvals in GitLab merge requests, with a signed audit trail.
* [Buddy](https://buddy.works) 💲 - Hosted CI/CD platform with native OpenTofu and Terraform plan, apply, and drift-detection actions, approval gates, and locked state storage.
* [env0](https://www.env0.com/) 💲 - Hosted IaC automation platform with native OpenTofu support, governance, cost estimation and drift detection.
* [Harness IaCM](https://www.harness.io/products/infrastructure-as-code-management) 💲 - Infrastructure as Code Management with native OpenTofu support, pipelines, policy enforcement and drift detection.
* [Nojam](https://nojam.io) 💲 - Self-hosted orchestrator that plans OpenTofu and Terraform changes to HashiCorp Vault and OpenBao on pull requests and applies only the approved plan.
* [Scalr](https://scalr.com) 💲 - Hosted alternative to Terraform Cloud with native OpenTofu support, OPA policies and a private module registry.
* [Semaphore UI](https://semaphoreui.com/) - Self-hosted web UI and API for scheduling and running Ansible, Terraform/OpenTofu and other DevOps automation tasks.
* [Spacelift](https://spacelift.io/) 💲 - Hosted IaC orchestration platform with native OpenTofu support, policy as code, drift detection and private workers.
* [Terramantle](https://terramantle.dev) 💲 - Free hosted module, state backend and private registry that maps module and provider dependencies and surfaces security, drift, and usage insights across your workspaces.

### Registry

* [citizen](https://github.com/outsideris/citizen) ⭐ 651 | 🐛 44 | 🌐 JavaScript | 📅 2026-12-31 - Private registry for modules and providers with support for multiple databases and storages.
* [terralist](https://github.com/terralist/terralist) ⭐ 533 | 🐛 26 | 🌐 Go | 📅 2027-01-01 - Private registry for providers and modules.
* [terrareg](https://github.com/MatthewJohn/terrareg) ⚠️ Archived - Open-source modules registry with UI, optional Git integration and deep analysis.
* [boring-registry](https://github.com/boring-registry/boring-registry) ⭐ 310 | 🐛 20 | 🌐 Go | 📅 2027-01-01 - An open-source module and provider registry compatible with OpenTofu.
* [tapir](https://github.com/PacoVK/tapir) ⭐ 239 | 🐛 33 | 🌐 Java | 📅 2026-12-27 - Private registry for modules and providers with a UI.
* [terraform-registry](https://github.com/nrkno/terraform-registry) ⭐ 119 | 🐛 20 | 🌐 Go | 📅 2026-12-22 - Modules registry with authentication and support for multiple backends.
* [terustry](https://github.com/veepee-oss/terustry) ⭐ 72 | 🐛 0 | 🌐 Rust | 📅 2024-08-13 - Proxy registry for providers.
* [hermitcrab](https://github.com/seal-io/hermitcrab) ⭐ 51 | 🐛 5 | 🌐 Go | 📅 2025-11-20 - Registry network mirroring service compatible with OpenTofu.
* [petra](https://github.com/devoteamgcloud/petra) ⭐ 45 | 🐛 10 | 🌐 Go | 📅 2024-06-06 - Private registry manager using Google Cloud Storage.
* [terrac](https://github.com/haoliangyu/terrac) ⭐ 33 | 🐛 7 | 🌐 TypeScript | 📅 2026-01-30 - Minimal private module registry compatible with OpenTofu.
* [tofuref](https://github.com/djetelina/tofuref) ⭐ 30 | 🐛 2 | 🌐 Python | 📅 2026-07-23 - TUI for OpenTofu provider registry.
* [Depot Packages](https://depot.dev/docs/packages/terraform) 💲 - Managed private registry for modules and providers, with a cache for OpenTofu Registry providers.
* [GitLab Module Registry](https://docs.gitlab.com/user/packages/terraform_module_registry/) - Use GitLab projects as a private registry for Terraform modules.
* [library.tf](https://library.tf/) - An indexer of registries for providers and modules with insights and documentation.

### Helpers

* [TerraVision](https://github.com/patrickchugh/terravision) ⭐ 1,727 | 🐛 15 | 🌐 Python | 📅 2027-01-01 - Generate cloud architecture diagrams with official AWS, Azure and GCP icons from OpenTofu or Terraform code.
* [terratag](https://github.com/env0/terratag) ⭐ 1,059 | 🐛 3 | 🌐 Go | 📅 2026-12-31 - CLI tool allowing for tags or labels to be applied across an entire set of OpenTofu/Terraform files.
* [Pike](https://github.com/JamesWoolfenden/pike) ⭐ 941 | 🐛 7 | 🌐 HCL | 📅 2027-01-01 - Calculates the IAM permissions needed to run your OpenTofu or Terraform code.
* [tfupdate](https://github.com/minamijoyo/tfupdate) ⭐ 660 | 🐛 20 | 🌐 Go | 📅 2026-12-30 - Update version constraints in your Terraform / OpenTofu configurations.
* [tfschema](https://github.com/minamijoyo/tfschema) ⭐ 315 | 🐛 4 | 🌐 Go | 📅 2026-05-04 - Schema inspector for providers.
* [tfsort](https://github.com/AlexNabokikh/tfsort) ⭐ 240 | 🐛 8 | 🌐 Go | 📅 2027-01-01 - Sorts variables and outputs in OpenTofu and Terraform files, including `.tofu` files.
* [OpenTofu Language Server](https://github.com/opentofu/tofu-ls) ⭐ 197 | 🐛 17 | 🌐 Go | 📅 2026-11-24 - The OpenTofu Language Server.
* [Cloudwright](https://github.com/xmpuspus/cloudwright) ⭐ 34 | 🐛 5 | 🌐 Python | 📅 2027-01-01 - AI-assisted tool that turns natural-language or YAML architecture specs into OpenTofu/Terraform configuration, with cost estimates and compliance reports.
* [OpsCrew](https://github.com/opscrew-hub/opscrew) ⭐ 18 | 🐛 8 | 🌐 TypeScript | 📅 2027-01-02 - Generates OpenTofu configuration and deployment workflows from an application repository.
* [zed Extension](https://github.com/ashpool37/zed-extension-opentofu) ⭐ 8 | 🐛 3 | 🌐 Tree-sitter Query | 📅 2025-06-27 - Extension for the Zed Editor.
* [bare-devcontainer/templates](https://github.com/bare-devcontainer/templates/tree/main/src/opentofu) ⭐ 3 | 🐛 1 | 🌐 Shell | 📅 2027-01-01 - Security-focused OpenTofu dev container with tofu-ls and a plugin cache volume. The base image is available at [bare-devcontainer/images](https://github.com/bare-devcontainer/images/tree/main/src/opentofu) ⭐ 2 | 🐛 1 | 🌐 Shell | 📅 2027-01-01.
* [VS Code Extension](https://open-vsx.org/extension/OpenTofu/vscode-opentofu) - Extension for Visual Studio Code with the OpenTofu Language Server adds editing features for OpenTofu files such as syntax highlighting, IntelliSense, code navigation, code formatting, module explorer.

## Learning

* [Getting Started with OpenTofu (LFEL1009)](https://training.linuxfoundation.org/express-learning/getting-started-with-opentofu-lfel1009/) - Free, self-paced Linux Foundation course of about 90 minutes with hands-on exercises and a badge.
* [Infrastructure automation with OpenTofu](https://www.udemy.com/course/infrastructure-automation-with-opentofu-hands-on-devops/) 💲 - Learn infrastructure provisioning with lectures, quizzes, hands-on demos and coding exercises.
* [Migrating From Terraform To OpenTofu](https://www.youtube.com/watch?v=v9rJgtHzxUk) - Introduction to OpenTofu history and how to migrate.
* [OpenTofu Course](https://killercoda.com/quincycheng/course/course_opentofu) - Interactive tutorials.
* [OpenTofu for Beginners](https://dometrain.com/course/opentofu-for-beginners/) 💲 - Course of 42 lessons, each a graded lab run in the browser against a real OpenTofu install.
* [OpenTofu Getting Started](https://opentofu.org/docs/intro/) - Official introduction to installing OpenTofu and the core init, plan and apply workflow.
* [OpenTofu migration guide](https://opentofu.org/docs/intro/migration/) - Official step-by-step guide to switching an existing Terraform project to OpenTofu.
* [OpenTofu: A Beginners Guide to a Terraform Fork](https://kodekloud.com/courses/opentofu-a-beginners-guide-to-a-terraform-fork-including-migration-from-terraform) 💲 - Video course with browser-based labs, covering the basics through modules and migration from Terraform.
* [Terraform Academy OpenTofu Practitioner Path](https://www.terraformacademy.app/max/labs/opentofu-basics.html) 💲 - Interactive browser-based lab on OpenTofu basics, including state and plan encryption.
* [Terraform in Depth](https://www.manning.com/books/terraform-in-depth) 💲 - Book with OpenTofu sections.

## Media

* [OSS EU 2023 - Announcement](https://www.youtube.com/watch?v=Ha77rpusEDM\&t=1190s)
* [OSS EU 2023 - Project Overview](https://www.youtube.com/watch?v=-8sOE9-icmY\&t=15116s)
* [Code To Cloud - Getting Started With OpenTofu](https://www.youtube.com/watch?v=HeUz6TMg82U)
* [CNCF - OpenTofu Day Europe 2024](https://www.youtube.com/playlist?list=PLnVotLM2Qsyiw_6Pd_9WxRRLdrUAs3c1c)
* [CNCF - OpenTofu Day North America 2024](https://www.youtube.com/playlist?list=PLnVotLM2QsyhhCO5TgEUsAip601j3NUlm)
* [CNCF - OpenTofu Day Europe 2025](https://www.youtube.com/playlist?list=PLj6h78yzYM2P1WUOx9Ny6Q3JJxiAs1A3M)
* [CNCF - OpenTofu Day North America 2025](https://www.youtube.com/playlist?list=PLj6h78yzYM2MATqCH0Tux6phUq9o4-lnG)
* [CNCF - OpenTofu Day Europe 2026](https://www.youtube.com/playlist?list=PLj6h78yzYM2MW9GCPuLLzryH96c1Ah_mM)
* [CNCF - OpenTofu Day North America 2026](https://www.youtube.com/playlist?list=PLaErU6su-iDc)

## Podcasts

<!-- DESC, from most recent to oldest. -->

* [SE Radio: Christian Mesh on OpenTofu](https://se-radio.net/2025/01/se-radio-652-christian-mesh-on-opentofu/)
* [Kubernetes Podcast - OpenTofu, with Ohad Maislish](https://kubernetespodcast.com/episode/232-opentofu/)
* [TheIaCPodcast - Expert Panel on OpenTofu GA Release, Licensing, and OSS Future](https://www.theiacpodcast.com/episode/expert-panel-on-opentofu-ga-release-licensing-and-oss-future)
* [Contributor - Community-Driven IaC](https://www.contributor.fyi/opentofu)
* [Ned in the Cloud - IaC Live Stream](https://www.youtube.com/watch?v=p0vDydkUWB4)
* [Arrested DevOps - What's Up With Open Terraform?](https://www.arresteddevops.com/open-tofu/)
* [OpenObservability - Terraform is no longer open source. Is OpenTF the successor?](https://www.youtube.com/watch?v=5QdUs9VKq5g)
* [Oxide and Friends - Fork in the road for Terraform?](https://www.youtube.com/watch?v=QaU94LY891M)
* [Changelog - OpenTF for an open Terraform](https://changelog.com/podcast/556)

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2027-01-02._
