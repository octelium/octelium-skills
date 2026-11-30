# Access requests in Slack, Jira and webhooks

Open **Access → Integrations** in the console. Each saved Integration has a **Setup guide**
tab with callback URLs for its assigned ID. Copy the URL for the specific action. The
provider must be able to reach it over HTTPS. Enter credential values under **Access →
Secrets → Create** and select those Secrets by name in the Integration. Configure reviewers
in the access Policy.

## Slack

1. Create a Slack app from scratch in the workspace where people will review requests.
   Use HTTP request URLs with Socket Mode off. Under **OAuth & Permissions → Bot Token
   Scopes**, grant `chat:write` for messages, and `users:read` plus `users:read.email`
   for email discovery. Add `im:write` for direct delivery and `commands` if people will
   request access with a slash command. Install the app to the workspace. Reinstall after
   changing scopes. [Slack apps](https://api.slack.com/apps),
   [Slack email scope](https://docs.slack.dev/reference/scopes/users.read.email/).
2. Copy the **Bot User OAuth Token** from **OAuth & Permissions** and the **Signing Secret**
   from **Basic Information → App Credentials** into two access Secrets. For a shared review
   channel, invite the bot and copy the channel ID from Slack. Under **Access → Integrations
   → Create**, choose **Slack**.
   Select the corresponding Secrets in **Bot token** and **Signing secret**, enter the
   **Channel ID** for shared delivery, and save.
3. Choose **Synchronize now**. Octelium calls `auth.test` and records the workspace.
   In the Slack app, enable **Interactivity & Shortcuts** and set its **Request URL** to
   the Integration's URL ending in `/slack/interactions`. Save it. Event Subscriptions
   are optional for this workflow. [Slack interactivity](https://docs.slack.dev/interactivity/handling-user-interaction/).
4. For request creation, register a slash command such as `/octelium` with the separate
   URL ending in `/slack/commands`. For example, `/octelium request cat:production-support
   --duration=30m investigate incident` submits a request for that Catalog. Access rules
   still decide the outcome. [Slack slash commands](https://docs.slack.dev/interactivity/implementing-slash-commands/).
5. Select **Resolve identity** with the reviewer's Slack member ID. Email discovery needs a
   provider-reported email matching exactly one core User's email. A successful resolution
   creates or refreshes the linked account. Choose **Shared destination** in the Policy for a
   channel or **Each reviewer** for DMs. A DM-only Integration can leave **Channel ID** empty.

## Jira Cloud

1. Pick a project, an issue type available there (default `Task`), and two distinct
   workflow statuses reachable by reviewers, e.g. `Approved` and `Declined`. The
   automation account needs Browse Projects, Create Issues, Edit Issues and Add Comments
   there, and Browse users and groups for user lookup. The reviewer needs permission to
   transition the issue in Jira and eligibility for the current review step in Octelium.
2. For a Jira site URL such as `https://example.atlassian.net`, use the Atlassian
   account email and an API token issued **without scopes**. Atlassian documents a separate
   `api.atlassian.com/ex/jira/{cloudId}` gateway for scoped tokens. Octelium uses the
   configured site for both REST calls and issue links. Store the token and a separate
   randomly generated webhook signing secret in access Secrets.
   [Atlassian API token types and URLs](https://support.atlassian.com/atlassian-account/docs/manage-api-tokens-for-your-atlassian-account/).
3. Under **Access → Integrations → Create**, choose **Jira**. Enter **Site URL** and
   **Account email** and select the **API token** Secret. Fill in **Project key** and
   **Issue type**. Under **Decisions from Jira**, set **Approving status** and **Rejecting
   status** to the workflow status names and select the **Webhook secret**. Save, then
   choose **Synchronize now**. A successful `/rest/api/3/myself` check verifies
   the account credentials. Issue creation and inbound transitions need a separate test.
4. In Jira **Settings → System → WebHooks**, create an enabled webhook. Copy the Integration
   URL ending in `/jira/webhook`, supply the same webhook secret, filter to the project
   (e.g. `project = ACCESS`), select the issue-updated event and include the body.
   Octelium verifies `X-Hub-Signature` and reads the status transition from the event's
   changelog. A comment or a change to another field does not submit a decision.
   [Jira Cloud webhooks](https://developer.atlassian.com/cloud/jira/platform/webhooks/).
5. Use **Resolve identity** with the reviewer's Atlassian account ID. Check which email
   Jira exposes to the automation account and the corresponding core User's email.
   Choose **Shared destination** and enable decisions from the message in the Policy. Transition
   the resulting issue as the eligible reviewer and check the decision in the access portal.

## Connect the Integration to a Policy

1. In **Access → Policies**, open the rule that requires review for the target Catalog or
   Service. Under **Review steps**, open the intended step and check **Reviewer Groups** or
   **Reviewer Users**, **Approvals needed** and the timeout.
2. Under **Present it in Slack, Jira or a webhook**, choose **Add delivery**, select the
   Integration and choose who receives it. Enable **Reviewers can approve or reject from
   the message** for interactive reviews. Leave it off for a link to the portal.
3. For a separate outcome notification, open **Announce the outcome → Add notification**
   on the rule. Slack supports direct delivery to the **Requester** or **Subject**. Jira
   and generic webhooks use **Shared destination**. Save the Policy.

Submit a request for a test Catalog or Service that matches this rule. Check the current
review step, the Integration's **Activity** tab, the external message or issue, and the
decision recorded in Octelium. If nothing arrives, check the matched rule, destination and
delivery error. If a click or transition has no effect, check the signed callback URL,
identity resolution and eligibility on the **current** step. Receiving the message or
belonging to its channel does not confer reviewer authority.

## Generic signed webhook

1. Under **Access → Integrations → Create**, choose **Webhook**. Enter the receiving HTTPS
   endpoint in **Delivery URL** and select the outbound **Signing secret**. For outbound
   notifications a shared destination is sufficient. Synchronization validates the URL
   locally. Trigger a matching request to test delivery.
2. Verify `X-Octelium-Timestamp` (Unix seconds, five-minute skew) and
   `X-Octelium-Signature` (`sha256=` plus hex HMAC-SHA256). Sign the timestamp, a literal
   colon and the original body bytes, in that order. Compare in constant time before
   processing. Handle redelivery and update the presentation identified by `bindingName`
   on `created`, `updated` and `closed`. Return a 2xx response after accepting it.
3. To accept decisions, select a separate **Inbound secret**, choose an
   interactive review surface and sign the POST to the Integration's **Inbound URL** with
   that secret and the same scheme. Derive `externalActorID` from the authenticated actor's
   email. Send `action: setReviewDecision`, the delivered `bindingName`, a stable `eventID`
   for retries and `decision: APPROVE` or `REJECT`. Check the response's `isAccepted` and
   `message`. For request creation use `action: createRequest` with a resource such as
   `cat:production-support`, a duration such as `30m` and the justification.
