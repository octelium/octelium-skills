# Connect a device management provider

**Enterprise → Device Managers** connects an EDR, MDM or device trust platform to
Octelium. A DeviceManager reads the vendor's inventory. Octelium then tries to bind a
core Device to one inventory entry and uses that entry for posture. The console labels
DeviceManagers an **alpha feature** in Enterprise v0.41.0.

## Set up the provider

Create the vendor credential for the intended tenant and scope. Save its secret value
under **Enterprise → Secrets**. Open **Enterprise → Device Managers → Create**, name
the manager and choose the provider below.

| Provider | Vendor setup | Fields in the DeviceManager form |
| --- | --- | --- |
| **Microsoft Intune** | Register a Microsoft Entra app in the Intune tenant. Add the Microsoft Graph **Application** permission `DeviceManagementManagedDevices.Read.All`, grant admin consent, and create a client secret. Use its **value**. The tenant needs an active Intune license. [Graph managed devices](https://learn.microsoft.com/en-us/graph/api/intune-devices-manageddevice-list?view=graph-rest-1.0). | Enter **Tenant ID**, **Client ID** and the **Client secret** Secret. Select the tenant's **Cloud**. Under **Inventory scope**, use a supported Graph filter if needed. Under **Compliance**, choose explicitly whether devices in a grace period or assessed by Configuration Manager count as compliant. |
| **Jamf Pro** | In Jamf Pro create an API Role with **Read Computers**, assign it to an enabled API Client, and generate its client secret. The connector obtains a token and lists computer inventory. [Jamf API roles and clients](https://developer.jamf.com/jamf-pro/docs/client-credentials), [computer inventory](https://developer.jamf.com/jamf-pro/reference/get_v4-computers-inventory). | Set **Server URL** to the Jamf Pro server and enter **Client ID** and **Client secret**. If compliance is needed, enter the names of the relevant smart computer groups in **Compliant groups**. Leaving it empty yields no compliance signal from Jamf. |
| **CrowdStrike Falcon** | Create a Falcon API client with **Hosts: Read**. Add **Zero Trust Assessment: Read** if collecting those scores. [Falcon Hosts](https://developer.crowdstrike.com/api-reference/collections/hosts/), [Zero Trust Assessment](https://developer.crowdstrike.com/api-reference/collections/zero-trust-assessment/). | Set **Client ID** and **Client secret**. Set **Falcon cloud** if needed. Switch off **Collect the Zero Trust Assessment** if using only hosts. **Member CID** selects a child tenant and **Host filter** takes a Falcon Query Language filter. |
| **SentinelOne** | Create a service user in the tenant's management console with read access to agents for the intended sites/accounts. Copy its API token. The connector reads `/web/api/v2.1/agents`. [SentinelOne management console credentials](https://github.com/Sentinel-One/ai-siem/blob/main/plugins/s1-secops-skills/docs/credentials.md). | Enter the HTTPS **Management URL** and select the **API token**. Set **Site IDs** or **Account IDs** to limit collection. |
| **1Password Device Trust** | In Device Trust settings, create a Device Trust API key. The default read-only access is sufficient for the connector's device and people lists. [Device Trust API keys](https://support.1password.com/device-trust-api/). | Select the **API token**. The default API URL is `https://api.kolide.com`. The connector reads devices and looks up registered owner emails in the people list. |
| **Fleet** | Obtain a Fleet API token for an identity allowed to list hosts in the intended scope. [Fleet REST API](https://fleetdm.com/docs/api/rest-api). | Enter the **Server URL** and select the **API token**. Under **Inventory scope → Hosts**, select all visible hosts, hosts without a team, or a specific team and its **Team ID**. |
| **Huntress** | Create a **User API Credential** with read access to the intended agents and copy the issued key and secret. [Huntress API credentials](https://support.huntress.io/hc/en-us/articles/4416826761235-Generating-API-Keys). | Enter the public **API key** and select the **API secret** Secret. Set **Organization IDs** to limit agent collection. |
| **Iru** | Obtain the tenant's Endpoint Management API URL and create a token with **Device list** permission. [Iru API](https://api-docs.iru.com/), [device list permission](https://support.kandji.io/kb/authorize-your-kandji-tenant-for-okta-workflows). | Set **API URL** to the tenant API base and select the **API token**. The connector appends `/api/v1/devices`. |

## Collect, bind and verify

1. Review **Applies to** and the provider's inventory scope. Under **Inventory collection**,
   leave periodic collection enabled for ongoing posture. **Stale after** must exceed the
   polling **Interval**. **Maximum observation age** limits how old the vendor's observation
   of an individual device may be. A successful poll can return an old device record.
2. Under **Device linking**, enable **Require an owner match** when that is the intended
   policy and the provider supplies owners. Intune, Jamf Pro, Iru and 1Password Device Trust
   support this option. The reported owner email must match the Device User's email.
3. Save and open the manager's details. Check the last successful collection and managed
   device count against the vendor inventory. For authentication errors, check the selected
   Enterprise Secret, tenant, read permissions and any site, team or host filters.
4. Open **Core → Devices**, select a known Device and inspect **Device manager** and
   **Posture**. Check the binding, assurance, owner and reported checks. A successful
   collection with zero linked Devices calls for checking the Device's identifiers and
   owner against the inventory. An ambiguous match, conflicting holder or owner mismatch
   needs investigation before using that Device's posture in a core Policy.
5. With several managers, use **Enterprise → ClusterConfig → Device managers** to set
   the selection order. With an empty list Octelium considers all managers in name order.
   With a configured list it considers only the listed managers, in order. This affects
   new bindings. Existing accepted bindings stay with their manager through an outage.
   **Reset binding** releases a specific Device's binding and starts selection again.
