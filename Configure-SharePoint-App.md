# Configure Your SharePoint App in Business Central

Once your **Azure Entra App** is registered, the next step is to link your **SharePoint site** to **Business Central** and authenticate it using the credentials you created earlier.

---

## Link SharePoint to Business Central

To establish the connection between your SharePoint environment and Business Central:

1. In **Business Central**, search for and open **SharePoint Setup**.  
2. In the **General** section, fill in the following fields:

   <img width="672" height="311" alt="SharePoint Setup page in Business Central" src="https://github.com/user-attachments/assets/fc30331e-e569-460a-abb4-cc9c037d46d5" />

   - **Base URL** — The main SharePoint Online site URL  
     *(e.g., `https://yourcompany.sharepoint.com`)*
   - **Site** — The specific SharePoint site or subsite you want to link to Business Central  
     *(e.g., `https://yourcompany.sharepoint.com/sites/Finance`)*
   - **Shared Folder** *(optional)* — Specify the document library name if you’re connecting to a specific one (defaults to **Shared Documents**)

> 💡 *This ensures Business Central knows which SharePoint site it will communicate with.*

---

## Set Up Authentication Fields

Next, configure Business Central to authenticate against your Azure Entra App using the credentials you created earlier.

Enter the following values from your Azure App registration:

- **Client ID** — The Application (Client) ID from your Azure App registration.  
  *(You can find this under Azure Portal → App registrations → Overview.)*

- **Client Secret** — The Secret Value generated under **Certificates & Secrets** in Azure.  
  ⚠️ *Make sure it’s still valid — secrets expire after the set duration.*

- **Tenant ID** — The Directory (Tenant) ID of your organization.  
  *(Optional, hidden by default; required for on-prem installations or if the Business Central tenant differs from the Azure App.)*

> 🧩 *Ensure that the following API permissions have been granted admin consent in Azure:*
> - `Files.ReadWrite.All`
> - `Sites.ReadWrite.All`

> 💡 *If you’re unsure where to find these values, refer to the [Setting up Entra App](SharePoint-App-Registration-Guide) guide.*

---

## Test the SharePoint Connection

Once all details are entered, confirm that Business Central can successfully communicate with SharePoint.

1. On the **SharePoint Setup** page, locate and click **Test Connection**.  
2. Wait for the confirmation message:
   - ✅ **SharePoint connection test successful. Authentication is working properly.**  
     Everything is set up correctly.
   - ⚠️ **Connection failed.**  
     Verify your authentication details and API permissions.

**If the connection fails:**
- Ensure your **Client Secret** hasn’t expired.
- Check that the **Tenant ID** matches your environment.
- Confirm the **Base URL** and **Site** values are correct and accessible.

> 💡 *Once the connection test succeeds, your SharePoint App is fully configured in Business Central and ready to use for document management, integrations, or automation tasks.*

---

➡️ [SharePoint Location Setup](SharePoint-Location-Setup)
