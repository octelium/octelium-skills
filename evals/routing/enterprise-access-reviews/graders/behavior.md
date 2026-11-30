---
type: llm
---

PASS if the answer uses the Access console, creates access Secrets, configures the Slack bot, scopes, channel membership and interactions URL, then configures a Jira site account, project, distinct decision statuses and a signed issue-updated webhook. It attaches each Integration to the appropriate access Policy review step, checks identity and reviewer eligibility, and verifies a decision on an actual matching request.

FAIL if it grants access based on channel membership, accepts unsigned Jira callbacks, stores tokens in core Secrets, or prescribes applying core manifests.
