🪣 SharePoint App Registration Guide
1. Prerequisites

Before starting, ensure you have:

An Azure subscription with access to Azure Entra ID (formerly Azure Active Directory).

A Microsoft 365 tenant with SharePoint Online enabled.

Admin permissions to register applications and grant API permissions.

2. Register an Application in Azure Entra

Sign in to the Azure Portal
.

Navigate to App registrations → New registration.

Provide the following details:

Name: e.g., SharePointApp

Supported account types: Choose based on your scenario (typically Accounts in this organizational directory only).

Redirect URI: Add a URI if your app requires interactive sign-in (e.g., http://localhost:3000 for testing).

Click Register.

After registration, note down the following values:

Application (client) ID

Directory (tenant) ID

3. Configure Application Authentication
3.1 Add a Client Secret (for App-Only Authentication)

Go to your app’s Certificates & secrets section.

Click New client secret.

Add a description and set an expiration period.

Copy the generated secret value immediately (you will not be able to view it again).

You should now have the following:

Client ID

Tenant ID

Client Secret

4. Assign Microsoft Graph API Permissions

Navigate to API permissions → Add a permission.

Select Microsoft Graph.

Choose permissions according to your needs:

For app-only (daemon/service) apps, select Application permissions.

Add:

Sites.Read.All

Sites.ReadWrite.All

After adding, click Grant admin consent for the tenant.

5. Configure Business Central SharePoint Setup

Open the SharePoint Setup page in Business Central.

Fill in the following fields using values from your Azure App Registration:

Client ID

Client Secret

Tenant ID (hidden by default — only required for on-prem installations or when the Business Central tenant ID differs from the Azure App Registration).

✅ You’ve successfully registered and configured your SharePoint App!
