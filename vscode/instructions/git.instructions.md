---
description: 'Git commit message and version control conventions'
applyTo: '**/*'
---

**git:**
* Every commit must have a concise subject line and a description body; never use a subject-only commit.
* Explain *what* changed and *why* in the body, not just a restatement of the subject.
* Use imperative mood in the subject (e.g., "Fix bug", not "Fixed bug").
* Follow the 50/72 rule: subject ≤ 50 characters, body lines wrapped at 72, separated by a blank line.
* Use a 12-digit commit hash in `Fixes:` tags and add a `Cc:` tag for the author of the fixed commit.
* Include a `Signed-off-by:` tag in every commit.
* Add required scopes for specific areas of the codebase:
  * Linux kernel: `drm/amdgpu:`, `drm/amd/display:`, or `drm/amdkfd:`
  * IGT: `tests/kms_atomic:` or `lib/amdgpu:`
* Never add AI attribution tags or trailers to commits:
  * `Assisted-by:`
  * `Co-authored-by: Copilot`
  * `Copilot-Session:`
  * `Generated-by:`
