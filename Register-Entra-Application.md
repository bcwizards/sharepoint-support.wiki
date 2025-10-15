🪣 SharePoint App Registration Guide
1. Prerequisites
* An Azure subscription with access to Azure Entra ID (Azure Active Directory).
* A Microsoft 365 tenant with SharePoint Online enabled.
* Admin permissions to register applications and grant API permissions.
________________________________________
2. Register an Application in Azure Entra
1.	Sign in to the Azure portal.
2.	Navigate to App registrations > New registration.
<img width="824" height="169" alt="Picture11" src="https://github.com/user-attachments/assets/64e9fe67-099d-4adf-9199-d1b82a4879a9" />

3.	Provide:
o	Name: e.g., SharePointApp
o	Supported account types: Choose based on your scenario (usually Accounts in this organizational directory only).
o	Redirect URI: Add a URI if your app requires interactive sign-in (e.g., http://localhost:3000 for testing).
 
4.	Click Register.
After registration, note down:
•	Application (client) ID
•	Directory (tenant) ID
 
________________________________________
3. Configure Application Authentication
3.1 Add Client Secret (for app-only auth)
1.	Go to your app’s Certificates & secrets section.
2.	Click New client secret.
3.	Add a description and set an expiration.
4.	Copy the generated secret value (you won’t see it again).
 
You now have:
•	Client ID
•	Tenant ID
•	Client Secret
 
________________________________________
4. Assign Microsoft Graph API Permissions
1.	Go to API permissions > Add a permission.
2.	Select Microsoft Graph.
3.	Choose permissions based on your needs:
o	For app-only (daemon/service apps): Application permissions
	Sites.Read.All and Sites.ReadWrite.All
 
 

4.	After adding, click Grant admin consent for the tenant.
 
________________________________________


5. Assign new values to SharePoint Setup in Business Central
1.	Go to SharePoint Setup page.
2.	Fill in the fields on the right hand side with the values from Azure App
3.	Tenant ID field is hidden by default and should only be used for on-prem installations or if the Business central tenant id differs from the Azure App Registration
 



✅ You’ve successfully registered and configured your SharePoint App!
