# Provision Users and Groups from a directory

In **Enterprise → Directory Providers → Create**, give the provider a name and select its
**Directory source**. With **SCIM**, the identity provider sends changes to Octelium. With
**Google Workspace** or **Keycloak**, Octelium reads the directory. Configure sign-in
separately under **Core → Identity Providers** if the Users also need SSO. Each provider's
details have a **Setup guide** tab with these steps and its saved values filled in.

## SCIM 2.0

1. Create an enabled **SCIM** DirectoryProvider for the provisioning application. Open its
   details and copy **SCIM endpoint**. The URL is
   `https://dirsync.octelium.<DOMAIN>/scim/<PROVIDER_ID>`. Use the whole displayed URL as
   the base. The provider ID is assigned by the Cluster. A cloud identity provider must
   reach `dirsync.octelium.<DOMAIN>` over HTTPS from the internet.
2. Choose **Generate token** and copy the bearer token directly to the provisioning
   application. The console shows it once. Octelium accepts it only as
   `Authorization: Bearer <token>`. Generating another token invalidates the current one
   immediately, so coordinate rotation with the provisioning administrator.
3. Configure the sending application using the steps for your provider below. Use
   `userName` as the matching attribute for Users and `displayName` for Groups. Octelium
   supports `eq` filters on `userName`, `externalId` and `displayName`. Map an email marked
   **primary** in the SCIM `emails` array: it becomes the core User's email.

The token stops working when the provider's **Runtime Session** expires, at most 6 months
after the first token. Generating a token again keeps that expiry. The details show the
expiry and warn 14 days before it. To renew, delete the Runtime Session shown in the
provider's details, generate a token and update the identity provider right away.

When a provisioned user's primary email matches an existing core User, Octelium links to
that User and replaces its spec, including its Groups, with what the identity provider
sends. Check existing Users before widening the scope. Deleting a user in SCIM deletes the
core User only if this provider created it; deleting a group deletes the core Group.

### Okta

1. Create an app integration that supports SCIM: on its **General** tab, edit **App
   Settings** and select **SCIM** provisioning. [Okta private SCIM integrations](https://developer.okta.com/docs/guides/scim-provisioning-integration-connect/main/).
2. Under **Provisioning → Integration**, set the **SCIM connector base URL**, use `userName`
   as the **Unique identifier field for users**, select **HTTP Header** authentication and
   supply the Octelium token in **Authorization**. Enable pushing new users and profile
   updates, plus **Push Groups** if needed. Test the connector and save, then enable the
   create, update and deactivate operations under **Provisioning → To App**.
   [Okta SCIM connection settings](https://help.okta.com/oie/en-us/content/topics/apps/apps_app_integration_wizard_scim.htm).
3. Assign a pilot user to the app. To provision memberships, configure a group under
   **Push Groups**. Okta doesn't support using the same group for app assignment and Group
   Push. [Okta assignment and Group Push](https://help.okta.com/en-us/content/topics/users-groups-profiles/app-assignments-group-push.htm).

Custom App Integration Wizard apps update users, group names and memberships with `PUT`,
so a pushed group's members are replaced by the list Okta sends.

### Microsoft Entra ID

1. In the Entra admin center, create a non-gallery enterprise application with **Create
   your own application**. In its **Provisioning** configuration set **Tenant URL** to the
   Octelium endpoint and **Secret Token** to the bearer token, choose **Test Connection**
   and save.
2. Review the user and group attribute mappings. Select **Sync only assigned users and
   groups** for a scoped rollout and assign a pilot under **Users and groups**. Nested
   group members are not provisioned. Start provisioning and inspect the provisioning logs;
   **Provision on demand** tests a single assigned user. The `aadOptscim062020` flag is not
   needed. [Microsoft Entra SCIM provisioning](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/use-scim-to-provision-users-and-groups).

Entra runs incremental cycles about every 40 minutes. It disables an unassigned user and
sends `DELETE` 30 days after the user is deleted in Entra.

### OneLogin

1. In **Apps → Add Apps**, add **SCIM Provisioner with SAML (Enterprise Schema)**. Its default
   template sends the email as the primary work email; the Core Schema template sends none.
2. On the **Configuration** tab, set **SCIM Base URL** and **SCIM Bearer Token**, leave
   **SCIM JSON Template** empty, save and select **Enable**. `userName` comes from the
   `scimusername` parameter; make it unique, such as the email.
3. On the **Provisioning** tab, select **Enable provisioning for**, clear the admin approval
   checkboxes, and choose **Suspend** (sends `active: false`) or **Delete** under **When
   users are deleted in OneLogin**. Save.
4. For groups, select **Groups** on the **Parameters** tab, move the groups to **Selected
   values** and select **Include in User Provisioning**. Add a rule that sets the app's
   groups, then **More Actions → Reapply Provisioning Mappings**.
5. Give a pilot user a role from the app's **Access** tab. [Create a SCIM app](https://developers.onelogin.com/scim/create-app),
   [test provisioning](https://developers.onelogin.com/scim/test-your-scim).

OneLogin documents its group membership request in two different ways. Check that the
pilot user appears in the core Group before rolling out.

### PingOne

1. In **Integrations → Provisioning**, add a **New Connection** and select the **SCIM
   Outbound** identity store. Set **SCIM Base URL**, **Users Resource** `/Users`, **Groups
   Resource** `/Groups`, **Authentication Method** **OAuth 2 Bearer Token** with the token
   in **OAuth Access Token**, and **Auth Type Header** **Bearer**. Test the connection.
2. Set **User filter expression** to `userName eq "%s"` and the **User Identifier** to the
   attribute mapped to `userName`. Enable creation, updates, disable and deprovision, choose
   the **Remove Action**, save and turn the connection on.
   [SCIM outbound connection](https://docs.pingidentity.com/pingone/integrations/p1_create_scim_connection.html).
3. Add a **New Rule** with PingOne as the source, add the connection, select users under
   **User Filter**, check that the email is mapped, add existing groups and turn the rule
   on. [Outbound provisioning rule](https://docs.pingidentity.com/pingone/integrations/p1_create_provisioning_rule_outbound.html).

PingOne uses the first value of a multivalue attribute and can't clear an attribute once
set.

### JumpCloud

1. In **Access → SSO Applications**, add a **Custom SAML App** or **URL Bookmark**. On its
   **Provisioning** tab, choose the custom SCIM integration and set **Base URL**, **Token**
   and a **Test User Email** that no core User has. Keep **Enable management of User Groups
   and Group Membership in this application** on for groups. Select **Test Connection**,
   then **Activate**; JumpCloud warns that **Save** loses the configuration.
2. Bind user groups on the application's **User Groups** tab. Every bound group and its
   members are provisioned; a group that is unbound stops syncing and is left as it is.
   [Integrate with Custom SCIM](https://jumpcloud.com/support/provision-and-manage-users-and-groups-in-apps-using-custom-scim-identity-management-integration).

### authentik

1. In **Applications → Providers**, create a **SCIM** provider with the endpoint as its base
   URL and the bearer token as its static token. Keep **SCIM Compatibility Mode** at
   **Default** and select **Exclude service accounts**. Group filters limit groups, not users.
2. Edit the application, add the provider under **Backchannel Providers** and save. Only
   users bound to the application are provisioned, but if none is bound, all users are.
   [authentik SCIM provider](https://docs.goauthentik.io/add-secure-apps/providers/scim/).

authentik sends each change as it happens and fully synchronizes once an hour. It updates
users with `PUT` and group members with `PATCH`; the sync tasks and logs are on the
provider's page.

### Verify provisioning

Provision one pilot user first. In **Core → Users** check the User's email, name and
Groups; in **Core → Groups** check the Group. Deactivate the pilot in the identity provider
and check that the core User is disabled. A 401 means the token is missing, expired or not
sent as `Bearer`. For a missing Group, inspect the sending app's group settings and its logs.

## Google Workspace

1. In a Google Cloud project, create a service account and a JSON key (**Keys → Add key →
   Create new key**). If key creation fails with `Key creation is not allowed on this
   service account`, the `iam.disableServiceAccountKeyCreation` or
   `iam.managed.disableServiceAccountKeyCreation` organization policy is enforced; the
   former is enforced by default for organizations created on or after May 3, 2024. Copy
   the numeric **Client ID** from **Advanced settings** and enable the Admin SDK API with
   `gcloud services enable admin.googleapis.com`.
2. As a Workspace super administrator, open **Security → Access and data control → API
   controls → Manage Domain Wide Delegation**. Authorize the numeric client ID for these
   scopes. Delegation usually applies within minutes but can take up to 24 hours.
   [Google domain-wide delegation](https://developers.google.com/identity/protocols/oauth2/service-account),
   [Directory API scopes](https://developers.google.com/workspace/admin/directory/v1/guides/authorizing).

   ```text
   https://www.googleapis.com/auth/admin.directory.user.readonly
   https://www.googleapis.com/auth/admin.directory.group.readonly
   https://www.googleapis.com/auth/admin.directory.group.member.readonly
   ```

3. In **Enterprise → Secrets**, create a Secret containing the complete JSON key. In the
   **Google Workspace** form, select it under **Service account Secret** and set
   **Impersonated administrator** to an administrator who can read the directory. **Customer
   ID** is required: use the ID from **Account → Account settings → Profile** in the Admin
   console, or `my_customer` for the impersonated administrator's account.
4. Save and choose **Synchronize now**. Compare a User's primary email, suspended status and
   direct group membership with Workspace. Only direct members of type `USER` are imported;
   nested groups are not expanded.

## Keycloak

Requires Keycloak 23 or later, which added `GET /admin/realms/<realm>/groups/<id>/children`.

1. In the target realm, create a client with **Client type** **OpenID Connect**. Turn
   **Client authentication** on and select **Service account roles**. Copy the secret from
   the **Credentials** tab.
2. On the client's **Service Account Roles** tab, assign the `realm-management` client role
   `view-users`, which includes `query-users` and `query-groups`. The token carries only the
   intersection of the client's role scope mappings and its service account roles.
   [Keycloak service accounts](https://www.keycloak.org/docs/latest/server_admin/).
3. Store the client secret in **Enterprise → Secrets**. In the **Keycloak** form enter
   **Server URL** (e.g. `https://sso.example.com`, with any path prefix), **Realm** and
   **Client ID**, and select the **Client Secret**. Octelium appends `/realms/<realm>/…`
   and `/admin/realms/<realm>/…`. Use a certificate the Cluster trusts.
4. Save and choose **Synchronize now**. A 403 after a successful token request means the
   token lacks `view-users`. Every subgroup becomes a core Group of its own.

## Pull synchronization

Google Workspace and Keycloak are read only when someone chooses **Synchronize now**,
unless **Polling** is set; intervals under 5 minutes run every 5 minutes. A
synchronization that runs longer than 3 minutes is stopped and shows **Failed**; the
reason is in the logs of the Cluster's dirsync component. A directory user whose email
matches an existing core User is linked to it, and the directory then manages its name,
email, status and Groups. Suspended (Google) or disabled (Keycloak) users become disabled.
Removed users are deleted only if this provider created them and no other provider shares
them; otherwise only the link is removed. Removed groups are deleted unless another provider
shares them.
