# Security

Problems found in this system and how they were fixed. Each entry is added
once its fix is deployed.

## Pinned images carried known critical vulnerabilities

**Found:** the first image scan reported critical vulnerabilities, with fixes
already released, in both pinned container images: the workflow engine and
the reverse proxy. Pinning had kept the stack stable, and it had also kept
those vulnerabilities in place.

**Fixed:**

- Both images were upgraded to patched releases and redeployed, each after a
  backup and a read of the breaking changes, with the rollback written down.
- The image scan runs on every infrastructure change and once a week, because
  new vulnerabilities are published against images that haven't changed.
- Only critical vulnerabilities with a released fix fail the build. Everything
  else is reported, so the check stays strict without becoming noise.
- An exemption for two vulnerabilities that could not be reached here carried
  an expiry date, so it could not become permanent. The next upgrade removed
  it.
- Upgrades go to releases that have been out for at least two weeks, so a
  broken release has time to surface before it reaches production.

## Nothing checked commits for secrets

**Found:** nothing stopped a credential from being committed, and the
project was about to create its first real one, a cloud service account key.

**Fixed:**

- A gitleaks pre-commit hook blocks a commit that contains a secret, and CI
  scans the full history on every push and pull request.
- Custom rules catch what generic scanners miss: phone numbers,
  company tax IDs and Google Sheet IDs.
- CI fails on workflow exports that carry execution data, which can hold real
  customer messages.
- Every GitHub Action is pinned to a commit SHA and runs with read-only
  permissions.
