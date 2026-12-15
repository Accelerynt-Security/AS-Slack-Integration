# AS-Slack-Integration

Author: Accelerynt

For any technical questions, please contact [info@accelerynt.com](mailto:info@accelerynt.com)

This playbook is intended to be run from a Microsoft Sentinel incident. It will post a message to the Slack channel you specify containing the incident title, description, severity, related entity information, and a link back to the incident.

![Slack_Demo](Images/Slack_Demo.png)

> [!NOTE]
> Estimated Time to Complete: 20 minutes

> [!TIP]
> Required deployment variables are noted throughout. Reviewing the deployment page and filling out fields as you proceed is recommended.

#

### Requirements

The following items are required under the template settings during deployment:

* **Slack Bot Token** - a bot token for a Slack app with the `chat:write` scope that has been added to the target channel. [Documentation link](#create-a-slack-app)
* **Slack Channel Id** - the ID of the Slack channel to post Microsoft Sentinel incident information to. [Documentation link](#create-a-slack-app)
* **Azure Key Vault Secret** - this will be used to store your Slack bot token. [Documentation link](#create-an-azure-key-vault-secret)

#

### Setup

#### Create a Slack App

From your Slack workspace, navigate to https://api.slack.com/apps/ and click the "**Create a new Slack app**" button and select the "**From Scratch**" option.

![Slack_App_1](Images/Slack_App_1.png)

Enter "**Microsoft Sentinel**" for the app name and then select a workspace. Finally, click "**Create App**".

![Slack_App_2](Images/Slack_App_2.png)

Next, add permissions to the app so it can post messages in channels. From the "**Basic Information**" section of your newly created app, click "**Permissions**".

![Slack_App_3](Images/Slack_App_3.png)

Scroll down to the "**Scopes**" section and click the "**Add an OAuth Scope**" button under "**Bot Token Scopes**". Select the "**chat:write**" option.

![Slack_App_4](Images/Slack_App_4.png)

Scroll back up to the top of the page and click the "**Install to Workspace**" button, which should now be green.

![Slack_App_5](Images/Slack_App_5.png)

Click "**Allow**" and then copy the entire value in the "**Bot User OAuth Token**" field. This will be stored in Azure Key Vault.

![Slack_App_6](Images/Slack_App_6.png)

If you would like, you can also add the Microsoft Sentinel logo under "**Display Information**". This section is located under the "**Basic Information**" menu option.

![Slack_App_7](Images/Slack_App_7.png)

Your Slack app is now configured. However, before it can post messages, it needs to be invited to the desired channel. Type "**/invite**" in the desired channel, then select the "**Add apps to this channel**" option.

![Slack_App_8](Images/Slack_App_8.png)

Find your Microsoft Sentinel app and click "**Add**".

![Slack_App_9](Images/Slack_App_9.png)

Lastly, take note of your channel ID, as it will be needed for deployment. This can be found by running the browser version of Slack and looking at the URL of the desired channel:

`https://app.slack.com/client/{workspace-id}/{channel-id}`

#### Create an Azure Key Vault Secret

Navigate to the Azure Key Vaults page: https://portal.azure.com/#view/HubsExtension/BrowseResource/resourceType/Microsoft.KeyVault%2Fvaults

Navigate to an existing Key Vault or create a new one. From the Key Vault overview page, click the "**Secrets**" menu option, found under the "**Settings**" section. Click "**Generate/Import**".

![Slack_Key_Vault_1](Images/Slack_Key_Vault_1.png)

Choose a name for the secret, such as "**slack-bot-token**", and enter the Slack bot token copied in the [previous section](#create-a-slack-app) in the "**Value**" field. Enter the token only, without a "Bearer" prefix. All other settings can be left as is. Click "**Create**".

![Slack_Key_Vault_2](Images/Slack_Key_Vault_2.png)

> [!IMPORTANT]
> Your Key Vault must be configured with the **Azure role-based access control (RBAC)** permission model. The automated role assignment performed by this template requires the RBAC model; Vault Access Policies (legacy) are not supported by the automated deployment. To switch a Key Vault from Access Policies to RBAC, navigate to the "**Access configuration**" menu option under the "**Settings**" section and select "**Azure role-based access control**". Existing secrets, keys, and certificates are not affected by this change.

> [!WARNING]
> Switching a Key Vault from Access Policies to RBAC invalidates all existing access policies on that Key Vault. Any other application or user relying on those policies will lose access until equivalent role assignments are created. If the Key Vault is shared, create a new Key Vault for this playbook instead.

#

### Deployment

This single deployment creates the Microsoft Sentinel and Key Vault API connections, the Logic App, and the required role assignment. Both API connections authenticate with the Logic App's managed identity, so no connections need to be authorized after deployment.

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAccelerynt-Security%2FAS-Slack-Integration%2Fmain%2Fazuredeploy.json)
[![Deploy to Azure Gov](https://aka.ms/https://aka.ms/deploytoazuregovernbutton)](https://portal.azure.us/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAccelerynt-Security%2FAS-Slack-Integration%2Fmain%2Fazuredeploy.json)

Click the "**Deploy to Azure**" button and it will bring you to the custom deployment template.

In the **Project details** section:

* Select the **Subscription** and **Resource group** from the dropdown boxes you would like the playbook deployed to.

In the **Instance details** section:

* **Playbook Name**: This can be left as "**AS-Slack-Integration**" or you may change it.
* **Key Vault Name**: Enter the name of the Key Vault referenced in [Create an Azure Key Vault Secret](#create-an-azure-key-vault-secret).
* **Key Vault Resource Group**: Enter the resource group containing the Key Vault. The Key Vault must be in the same subscription as the playbook.
* **Key Vault Secret Name**: This can be left as "**slack-bot-token**" or changed to match the secret name you used.
* **Channel Id**: Enter the Slack channel ID noted in [Create a Slack App](#create-a-slack-app). This can be changed later by editing the **ChannelId** variable in the Logic App's **Initialize_Variables** action.

Towards the bottom, click on "**Review + create**".

![Slack_Deploy_1](Images/Slack_Deploy_1.png)

Once the resources have validated, click on "**Create**".

![Slack_Deploy_2](Images/Slack_Deploy_2.png)

The resources should take around a minute to deploy. Once the deployment is complete, you can expand the "**Deployment details**" section to view them.

![Slack_Deploy_3](Images/Slack_Deploy_3.png)

#

### Role Assignments

The following role assignment is created automatically by this deployment:

| Resource | Role | Purpose |
| --- | --- | --- |
| Azure Key Vault | **Key Vault Secrets User** | Allows the Logic App to retrieve the Slack bot token |

> [!IMPORTANT]
> The role assignment may take some time to propagate. If your Logic App is not running successfully immediately after deployment, please allow up to 10 minutes before retrying.

> [!NOTE]
> The user performing the deployment must hold the **Owner** role, or **Contributor** together with **User Access Administrator**, on the resource group containing the Key Vault, along with permission to deploy resources to the selected resource group. Most customers deploying Sentinel playbooks already have this level of access.

#

### Initial Run

This playbook is deployed in a **Disabled** state. After waiting for the role assignment to propagate, navigate to the Logic App overview page and click "**Enable**" to activate the playbook.

To test the playbook, open any incident in Microsoft Sentinel, select "**Actions**" > "**Run playbook**", and click "**Run**" next to the playbook. Then view the run from the Logic App's run history and verify that all steps completed successfully and that the message appears in your Slack channel.

#

### Running the Playbook

To run this playbook automatically on incidents in Microsoft Sentinel, navigate to "**Automation**" under "**Configuration**" in the left-hand menu.

Click the "**Create**" button and select the "**Automation Rule**" option from the dropdown.

![Nav_1](Images/Nav_1.png)

**1)** Enter a name for the automation rule.

**2)** Then stipulate the conditions for which you would like a Microsoft Sentinel incident to be sent to Slack. In the example below, criteria are set so that only incidents with medium or high severity will be posted in Slack.

**3)** Select the "**Run Playbook**" option under the "**Actions**" section.

**4)** Then select the name of the playbook that was just deployed from this page.

**5)** Review the default values under the "**Rule expiration**" and "**Order**" sections, then click "**Apply**".

![Nav_2](Images/Nav_2.png)

Once this saves, your new integration should run automatically.

> [!NOTE]
> If the playbook appears greyed out in the dropdown, Microsoft Sentinel has not yet been granted permission to run playbooks in its resource group. Click "**Manage playbook permissions**" and select the resource group the playbook was deployed to.

#

### Troubleshooting

**Deployment fails at the Key Vault role assignment:**
* Verify **Key Vault Resource Group** is correct and that the Key Vault is in the same subscription as the playbook.
* The deploying principal needs `Microsoft.Authorization/roleAssignments/write` on the Key Vault (e.g., Owner or User Access Administrator), along with permission to create deployments in the Key Vault's resource group.

**Logic App fails at "Get_secret" step:**
* Verify the Key Vault name and secret name are correct.
* Role assignment may still be propagating. Wait up to 10 minutes after deployment before retrying.
* Verify the Key Vault is configured for **Azure RBAC**. If it's on the legacy Access Policy model, the automated role assignment won't apply; either switch to RBAC from the Key Vault's "Access configuration" blade, or grant the Logic App's managed identity **Get** secret access manually via an Access Policy.

**Logic App run succeeds but no message appears in Slack:**
* The Slack API returns a successful HTTP status even when a post is rejected. Open the "**HTTP - Post Slack Message**" step in the run history and check the response body for `"ok": false` and the accompanying `error` value.
* `not_in_channel` - the Slack app has not been invited to the channel. See [Create a Slack App](#create-a-slack-app).
* `channel_not_found` - the **ChannelId** variable in the Logic App's `Initialize_Variables` action does not match a channel the app can see.
* `invalid_auth` or `not_authed` - the token stored in Key Vault is not a valid bot token. Verify the secret contains only the token value.
* `missing_scope` - the Slack app does not have the `chat:write` bot token scope.

**Logic App fails at "HTTP - Get IP Info" step:**
* IP entities are looked up using the free ip-api.com endpoint, which is rate limited. Incidents with a large number of IP entities may be throttled. Resubmit the run after a minute.

**Playbook does not run when an incident is created:**
* Verify the Logic App has been enabled. It is deployed in a **Disabled** state.
* Verify an automation rule is configured to run the playbook and that its conditions match the incident. See [Running the Playbook](#running-the-playbook).