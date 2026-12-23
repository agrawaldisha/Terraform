.terraform/ — Cache directory created by terraform init containing downloaded providers, modules, and local metadata. It is large, machine-specific, and regenerated automatically.

*.tfstate — The primary JSON state file mapping your HCL configuration to real cloud resources. It can store secrets in plain text and causes merge conflicts in Git.

*.tfstate.* — Backup, lock, and environment-specific state artifacts (such as terraform.tfstate.backup or prod.tfstate.12345) that carry the same sensitivity and drift risks as *.tfstate.

*.tfvars — Input variable files used to supply values at runtime. Ignore them if they contain credentials, API keys, or internal IPs; keep non-secret templates (like terraform.tfvars.example) tracked in Git.

crash.log — Diagnostic stack traces written when Terraform panics or crashes. They are noisy, tied to a specific run/CLI version, and may leak local paths or values.

Tip: Keep .terraform.lock.hcl tracked in Git so your team and CI/CD pipelines use the exact same verified provider versions. If any of these files were already committed earlier, run git rm --cached <path> to untrack them without deleting local copies.
