# Terraform Learning Guide

This guide gives you a structured path from zero to CI/CD-integrated Terraform. Every section points you at the right resources and asks you questions to answer yourself. The goal is not to hand you a working config — it is to build your mental model so you can write and debug Terraform confidently on your own.

Resist the urge to copy-paste. Type things out. Break them. Fix them. That is how this sticks.

---

## Stage 1: Core Mental Models (Before You Write a Single Line)

Before touching the CLI, you need to understand what Terraform actually is and what problem it solves. Skipping this produces engineers who cargo-cult configs without knowing what will happen when they run `apply`.

### What to Read

- **Terraform official intro**: https://developer.hashicorp.com/terraform/intro
- **How Terraform works (the execution model)**: https://developer.hashicorp.com/terraform/intro/how-terraform-works
- **The state file — what it is and why it exists**: https://developer.hashicorp.com/terraform/language/state
- **Providers — what they are and how they connect to APIs**: https://developer.hashicorp.com/terraform/language/providers

### What to Explore

Read the above, then sit with these questions. Do not move to Stage 2 until you can answer each one in plain language:

- What is the difference between `terraform plan` and `terraform apply`? What does the plan actually do under the hood?
- Why does Terraform need a state file? What would break if there was no state?
- What is a provider? What does it do at runtime?
- If two engineers both run `terraform apply` at the same time against the same state file, what happens? (Hint: look up state locking.)
- What does "desired state vs. actual state" mean, and where does Terraform resolve that diff?

---

## Stage 2: Installing and Getting Oriented on WSL2

### What to Read

- **Install Terraform on Linux**: https://developer.hashicorp.com/terraform/install#linux
  - You are on WSL2/Linux, so use the Linux install path. Look for the apt-based install via HashiCorp's package repo — it keeps your version manageable.
- **`tfenv` — a version manager for Terraform (highly recommended)**: https://github.com/tfutils/tfenv
  - Understand why version pinning matters before you need it. You will need it.

### What to Explore

- Install Terraform and verify it with `terraform version`.
- What does the `.terraform.lock.hcl` file do? When does it get created?
- What does `terraform init` actually download and where does it put it?

---

## Stage 3: Your First Configuration (Local, No Cloud)

Start locally. Do not wire up AWS/GCP/Azure yet. Use the `null_resource` or the `local` provider to get comfortable with HCL syntax, the plan/apply loop, and state — without the cost or auth complexity of a real cloud.

### What to Read

- **HCL language basics**: https://developer.hashicorp.com/terraform/language/syntax/configuration
- **Resources**: https://developer.hashicorp.com/terraform/language/resources/syntax
- **Variables**: https://developer.hashicorp.com/terraform/language/values/variables
- **Outputs**: https://developer.hashicorp.com/terraform/language/values/outputs
- **The `local` provider (great for learning without cloud costs)**: https://registry.terraform.io/providers/hashicorp/local/latest/docs
- **The `null` provider**: https://registry.terraform.io/providers/hashicorp/null/latest/docs

### What to Explore

Build something small — maybe a resource that writes a local file using the `local_file` resource. Then:

- Add a variable for the filename. Add a variable for the content.
- Add an output that prints the path where the file was written.
- Run `plan`, look at the output carefully, then run `apply`.
- Open your `terraform.tfstate` file and read it. What is in there?
- Change the filename variable. Run `plan` again. What does Terraform say it will do? Why?
- Run `terraform destroy`. What happens to the state file after?

### Self-Check Checkpoints

Can you answer these?

- What is the difference between `variable`, `local`, and `output`?
- What happens to state when you `destroy`?
- If you delete your `.tfstate` file manually and run `plan`, what does Terraform think?
- What does `terraform fmt` do, and when should you run it?
- What does `terraform validate` check, and what does it NOT check?

---

## Stage 4: Real Cloud Resources (Pick One Provider)

Now wire up a real provider. AWS is the most documented; GCP and Azure work just as well. The choice matters less than going deep on one.

### What to Read

- **AWS provider on the Terraform Registry**: https://registry.terraform.io/providers/hashicorp/aws/latest/docs
  - Start with something cheap and fast to create: an S3 bucket, an SSM parameter, a security group with no instances.
- **Authenticating to AWS from your local machine**: https://developer.hashicorp.com/terraform/tutorials/aws-get-started/aws-build
  - Pay attention to how credentials are passed. Understand the difference between hardcoding (never do this) and environment variables vs. AWS profiles vs. instance roles.
- **HashiCorp's AWS Get Started tutorial series**: https://developer.hashicorp.com/terraform/tutorials/aws-get-started
  - Work through this yourself. Understand each step before moving to the next.

### What to Explore

- Create a real AWS resource. Destroy it. Verify in the AWS console.
- Intentionally change something in the console (outside Terraform). Run `plan`. What does Terraform report? This is drift.
- What happens when you add `prevent_destroy = true` to a resource's `lifecycle` block and then run `destroy`?
- Where should you never put your AWS access key in a Terraform config?

### Self-Check Checkpoints

- How does Terraform authenticate to AWS when running on your laptop vs. in a CI/CD pipeline?
- What is the `terraform refresh` command, and why is it dangerous to run blindly?
- What does `ignore_changes` in a `lifecycle` block do, and when is it appropriate?

---

## Stage 5: Remote State (This Is Where Team Workflows Start)

Local state is fine for solo learning. The moment you work with a team or a CI/CD pipeline, local state is a footgun. Understand remote backends before you need them in production.

### What to Read

- **Backends overview**: https://developer.hashicorp.com/terraform/language/settings/backends/configuration
- **S3 backend (most common for AWS)**: https://developer.hashicorp.com/terraform/language/settings/backends/s3
- **State locking**: https://developer.hashicorp.com/terraform/language/state/locking
- **Terraform Cloud as a backend (free tier available)**: https://developer.hashicorp.com/terraform/tutorials/cloud/cloud-migrate

### What to Explore

- Set up an S3 bucket and DynamoDB table manually (just this once — you will automate it later). Configure Terraform to use it as a backend.
- What is a state lock? When does it get acquired and released?
- What happens if a `plan` or `apply` fails halfway through and the lock is not released?
- What is `terraform state list`? What is `terraform state mv`? When would you use the latter?

### Self-Check Checkpoints

- Why is a DynamoDB table required alongside an S3 backend for locking?
- What is the risk of two pipelines running `apply` against the same state simultaneously?
- What is `terraform_remote_state` data source, and when would you use it vs. SSM Parameter Store for cross-stack references?

---

## Stage 6: Modules

Modules are how you avoid copy-pasting resource blocks across environments. But premature abstraction is a real cost. Know when to modularize and when not to.

### What to Read

- **Module basics**: https://developer.hashicorp.com/terraform/language/modules/syntax
- **Writing reusable modules**: https://developer.hashicorp.com/terraform/language/modules/develop
- **The Terraform Registry — browse existing modules for patterns**: https://registry.terraform.io/browse/modules
- **Module composition (inputs, outputs, and interface design)**: https://developer.hashicorp.com/terraform/language/modules/develop/composition

### What to Explore

- Take one of your resource configs and refactor it into a module with explicit variable inputs and outputs.
- Call that module from a root module. Pass variables into it.
- What does a module's `outputs.tf` expose, and how do you consume it from the calling module?
- What is the difference between a root module and a child module?

### Self-Check Checkpoints

- When does it make sense to create a module? What signals tell you it is too early?
- What is the interface contract of a module? What makes a module easy vs. hard to use?
- How do you version a module when you publish it to the Terraform Registry or an internal Git source?

---

## Stage 7: CI/CD Pipeline Patterns for Terraform

This is where infrastructure automation gets interesting and where the most operational risk lives. A bad pipeline can trigger unplanned destroys on production. Study these options and decide which fits your use case — do not just pick the first one you see.

### The Core Pattern

Every Terraform CI/CD pipeline follows some variation of:

```
Pull Request opened
  -> terraform fmt --check      (formatting gate)
  -> terraform validate          (syntax/schema check)
  -> terraform plan              (show what will change, save as artifact)
  -> human reviews plan output
  -> merge / approval
  -> terraform apply             (execute the plan artifact)
  -> [optional] terraform destroy (in ephemeral/test environments only)
```

The critical question is: **who or what triggers `apply`, and against which state?**

### Tools to Research (Pick Your Path)

**GitHub Actions (native CI, flexible)**
- Official GitHub Actions docs for Terraform: https://developer.hashicorp.com/terraform/tutorials/automation/github-actions
- HashiCorp's own GitHub Action: https://github.com/hashicorp/setup-terraform
- Look for: how the plan output is posted as a PR comment, how the apply is gated on merge, how credentials are injected without hardcoding

**GitLab CI (if you are or will be in a GitLab environment)**
- Terraform with GitLab CI: https://docs.gitlab.com/ee/user/infrastructure/iac/
- Look for: artifacts passing plan files between stages, environment-scoped variables, protected branches triggering apply

**Atlantis (self-hosted, PR-driven automation)**
- https://www.runatlantis.io/
- Look for: how it comments plan output on PRs, how it enforces apply-after-merge, repo config via `atlantis.yaml`, RBAC model
- Key question: where does Atlantis run, and how does it authenticate to your cloud provider?

**Spacelift (managed, policy-aware)**
- https://spacelift.io/
- Look for: stack concept vs. workspace concept, OPA-based policy enforcement, drift detection scheduling, RBAC granularity
- Key question: how is Spacelift different from Terraform Cloud, and what does it add?

**Terraform Cloud / HCP Terraform**
- https://developer.hashicorp.com/terraform/cloud-docs
- Look for: run triggers, sentinel policy enforcement, workspace-level RBAC, VCS-driven workflows
- Key question: what does the free tier give you, and where does it hit a paywall?

### Questions to Guide Your Research

- What is the difference between a "speculative plan" and an "apply"? Why does that distinction matter for PR workflows?
- How do you prevent `apply` from running in a PR context but allow it after merge?
- How do you pass a saved plan file from a `plan` job to an `apply` job in a pipeline? Why do you want to apply the exact plan you reviewed, not re-generate it?
- How do credentials get injected into the CI runner? What is the difference between static credentials (bad) and OIDC-based dynamic credentials (better)?
- What is OIDC federation between GitHub Actions (or GitLab) and AWS, and why does it eliminate the need for long-lived access keys?

### Resources on OIDC for CI/CD (Read This Before You Touch Credentials in Pipelines)

- GitHub Actions OIDC with AWS: https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services
- Terraform tutorial on OIDC: https://developer.hashicorp.com/terraform/tutorials/aws/aws-oidc-github-actions

---

## Stage 8: Testing Terraform

"Does this config do what I think it does?" is a question you need to be able to answer before you touch production. There are layers to this.

### Layer 1: Static Analysis (Fast, No Cloud Required)

- **`terraform validate`**: Built-in. Checks syntax and schema. Does not catch logic errors or security issues.
  Docs: https://developer.hashicorp.com/terraform/cli/commands/validate

- **`tflint`**: Linter that catches provider-specific issues `validate` misses (e.g., invalid instance types, deprecated arguments).
  Repo: https://github.com/terraform-linters/tflint

- **`checkov`**: Static analysis for security and compliance misconfigurations. Checks against CIS benchmarks and common security rules.
  Docs: https://www.checkov.io/

- **`trivy`**: Broader security scanner that also covers Terraform IaC configs.
  Docs: https://trivy.dev/latest/docs/scanner/misconfiguration/

- **`tfsec`** (now merged into trivy, but still referenced widely):
  https://github.com/aquasecurity/tfsec

### Layer 2: Integration Testing (Requires a Real Cloud Account)

- **Terratest**: Go-based testing library. You write Go test functions that call `terraform apply`, make assertions against the real infrastructure, then call `terraform destroy`. This is the industry standard for module-level integration testing.
  Docs: https://terratest.gruntwork.io/
  Key questions to explore:
  - What does a Terratest test file look like structurally?
  - How do you handle cleanup if a test fails mid-run?
  - How do you parallelize Terratest runs without state conflicts?

- **Kitchen-Terraform**: Ruby-based alternative. Less common now but still used.
  https://github.com/newcontext-oss/kitchen-terraform

### Layer 3: Contract / Policy Testing

- **OPA (Open Policy Agent)**: Policy-as-code engine. Used in Spacelift and Terraform Cloud/Enterprise for plan-level enforcement.
  https://www.openpolicyagent.org/docs/latest/terraform/

- **Sentinel**: HashiCorp's own policy framework, available in Terraform Cloud/Enterprise.
  https://developer.hashicorp.com/sentinel/docs/terraform

### Self-Check Checkpoints

- What does `checkov` check that `terraform validate` does not?
- At what point in a CI pipeline should each layer of testing run (static vs. integration)?
- Terratest runs real `apply` — what is the cost and time implication of that for a CI pipeline? How do teams manage it?
- What is the difference between a policy check and a unit test in this context?

---

## Stage 9: Putting It Together

Once you have worked through the stages above, you will have enough context to design your own pipeline. At that point, ask yourself:

- What environment isolation strategy makes sense — workspaces, separate backends, or separate state files per environment?
- Where does the state backend live, and who has access to it?
- What is your blast radius if the pipeline runs `apply` against the wrong environment?
- What is your rollback story if an apply fails halfway?
- How do you handle secrets that Terraform needs (database passwords, API keys) without checking them into version control?

These are not rhetorical. Write down your answers before you write your pipeline config.

---

## Recommended Reading Order (Condensed)

1. Terraform intro and how it works (Stage 1)
2. Install, get tfenv, run `terraform version` (Stage 2)
3. Write your first config using the `local` provider, break and fix it (Stage 3)
4. Wire up one real cloud provider, create and destroy something real (Stage 4)
5. Move state to S3 + DynamoDB, understand locking (Stage 5)
6. Refactor into a module (Stage 6)
7. Read through all the CI/CD tool options before picking one (Stage 7)
8. Run `checkov` and `tflint` against your config, then write one Terratest test (Stage 8)

---

## A Note on the Learning Loop

Every time something unexpected happens — a plan shows a destroy you did not expect, an apply fails, the state gets into an odd state — that is a valuable moment. Do not just undo it. First ask: why did Terraform do that? What does the state file show? What does the plan output say?

The engineers who are good at Terraform are not the ones who never break things. They are the ones who have broken things enough times to know exactly why it broke and how to avoid it.

Good luck. The docs are good. Use them.
