# Provision Users and Groups from a directory

In **Enterprise → Directory Providers → Create**, give the provider a name and select its
**Directory source**. With **SCIM**, the identity provider sends changes to Octelium. With
**Google Workspace** or **Keycloak**, Octelium reads the directory. Configure sign-in
separately under **Core → Identity Providers** if the Users also need SSO.

## SCIM 2.0 with Okta or Microsoft Entra ID

1. Create an enabled **SCIM** DirectoryProvider for the provisioning application. Open its
   details and copy **SCIM endpoint**. The URL is
   `https://dirsync.octelium.<DOMAIN>/scim/<PROVIDER_ID>`. Use the whole displayed URL as
   the base. The provider ID is assigned by the Cluster.
2. Choose **Generate token** and copy the bearer token directly to the provisioning
   application. The console shows it once. Generating another token invalidates the
   current credential immediately, so coordinate rotation with the provisioning administrator.
3. Configure the sending application using the steps for your provider below. Use
   `userName` as the matching attribute for Users and `displayName` for Groups. Octelium
   supports equality lookups on these attributes. Map an email marked **primary** in
   the SCIM `emails` array so the core User gets the intended email.

### Okta

1. Open the app integration in the Okta Admin Console. Use an integration that supports
   SCIM 2.0 and enable SCIM provisioning. [Okta private SCIM integrations](https://developer.okta.com/docs/guides/scim-provisioning-integration-connect/main/).
   Under **Provisioning → Integration**, set the
   **SCIM connector base URL** and use `userName` as the unique identifier.
2. Select **HTTP Header** authentication and supply the Octelium token in **Authorization**.
   Enable pushing new users and profile updates, plus **Push Groups** if needed. Test
   the connector, save, and enable the requested create, update and deactivate operations
   under **Provisioning → To App**. [Okta SCIM connection settings](https://help.okta.com/oie/en-us/content/topics/apps/apps_app_integration_wizard_scim.htm).
3. Assign a pilot user to the app. To provision memberships, also configure a group under
   **Push Groups** and confirm its members are assigned to the app. Okta requires separate
   groups for app assignment and Group Push. Check the result in Okta and Octelium before
   expanding assignments. [Okta assignment and Group Push](https://help.okta.com/en-us/content/topics/users-groups-profiles/app-assignments-group-push.htm).

### Microsoft Entra ID

1. In the Entra admin center, create or select a **non-gallery enterprise application**.
   Open its **Provisioning** configuration. Set **Tenant URL** to the displayed Octelium
   endpoint and **Secret Token** to the generated bearer token. Choose **Test Connection**
   and save the configuration.
2. Review the user attribute mappings, the matching attribute, and the group mappings if
   groups are in scope. Select **Sync only assigned users and groups** for a scoped rollout.
   Assign a pilot identity under **Users and groups**, start provisioning and inspect the
   provisioning logs. **Provision on demand** can test an individual assigned user.
   [Microsoft Entra SCIM provisioning](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/use-scim-to-provision-users-and-groups).

### Verify provisioning

In **Core → Users** check the pilot User's email and Groups. In **Core → Groups** check
the provisioned Group. Test a membership change, and test deactivation on a disposable
identity if deprovisioning is part of the rollout. A connection test only exercises a
lookup. For a failed connection, check external HTTPS reachability and that the token and
endpoint came from the same enabled DirectoryProvider. For a missing Group, inspect the
sending app's group provisioning settings and the membership operation in its logs.

## Google Workspace

1. In the Google Cloud project, enable the **Admin SDK API** and create a service account
   for directory reads. This integration uses a service account JSON key and impersonates
   a Workspace administrator with access to Users, Groups and their members.
2. As a Workspace super administrator, open **Security → Access and data control → API
   controls → Manage Domain Wide Delegation**. Authorize the service account's **numeric
   client ID** for these three scopes. [Google domain-wide delegation](https://developers.google.com/identity/protocols/oauth2/service-account),
   [Directory API scopes](https://developers.google.com/workspace/admin/directory/v1/guides/authorizing).

   ```text
   https://www.googleapis.com/auth/admin.directory.user.readonly
   https://www.googleapis.com/auth/admin.directory.group.readonly
   https://www.googleapis.com/auth/admin.directory.group.member.readonly
   ```

3. In **Enterprise → Secrets**, create a Secret containing the complete service account
   JSON. In the **Google Workspace** DirectoryProvider form, select it under **Service
   account Secret**. Set **Impersonated administrator** to the Workspace admin's email.
   **Customer ID** can be left empty to use that admin's customer.
4. Save and choose **Synchronize now**. Confirm the completed synchronization and compare
   a User's primary email, suspended status and direct group membership with Workspace.
   The connector imports members of type `USER`. Enable **Polling** and set a **Polling
   interval** for recurring synchronization.

## Keycloak

1. In the target realm, create an **OpenID Connect** client for Octelium. Enable **Client
   authentication** and **Service accounts roles**. Assign its service account the
   `realm-management` client role `view-users` to read realm users and groups. Ensure the
   assigned role is in the client's effective scope. The connector uses client credentials
   and reads users, groups, child groups and group members via the Admin REST API.
   [Keycloak service accounts and realm administration](https://www.keycloak.org/docs/latest/server_admin/).
2. Copy the client's secret to **Enterprise → Secrets**. Select **Keycloak** in the
   DirectoryProvider form. Enter **Server URL** (e.g. `https://sso.example.com`, with any
   deployment base path), **Realm**, and **Client ID**. Select the **Client Secret**.
   Octelium appends the realm and API paths. Use a certificate the Cluster trusts.
3. Save, then choose **Synchronize now**. Check a completed synchronization and inspect a
   known User, Group and membership in the console. If token issuance succeeds but the
   synchronization fails with a forbidden response, check the service account's effective
   realm-management roles. Enable **Polling** and set its interval for recurring runs.

The pull connectors reconcile the visible directory. A matching email can link to an
existing core User. Removing a User or Group from the source can remove a directory-owned
resource, and group membership changes affect Policies that use those Groups. Check the
customer or realm and existing email matches before the first synchronization.
