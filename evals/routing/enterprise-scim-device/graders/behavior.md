---
type: llm
---

PASS if the answer creates a SCIM DirectoryProvider, uses its generated endpoint and token for provisioning in Entra, tests a scoped assignment and checks membership in Octelium. It configures Intune independently via a DeviceManager, uses Microsoft Graph application read permission and an enterprise Secret, and verifies collection, binding and posture on a known Device.

FAIL if it changes the SSO provider to enable provisioning, uses the SCIM bearer as an Intune credential, or treats a populated vendor inventory as proof of a compliant Octelium Device.
