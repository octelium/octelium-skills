---
type: llm
---

PASS if the answer creates a SCIM DirectoryProvider, generates its bearer token, and configures JumpCloud's custom SCIM integration with the endpoint and token, a test user email that no Octelium User has, Test Connection and then Activate. It binds a user group with one test user and checks the User and Group in Octelium. It says the token expires with the provider's Runtime Session, at most 6 months after the first token, and how to renew it.

FAIL if it uses Google Workspace or Keycloak pull synchronization for JumpCloud, sets up JumpCloud as an IdentityProvider instead of provisioning, tells the user to select Save instead of Activate, or claims the token never expires.
