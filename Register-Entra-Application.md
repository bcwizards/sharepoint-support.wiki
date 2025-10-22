# SharePoint App Registration Guide

---

## 1. Prerequisites

Before starting, make sure you have:

- **An Azure subscription** with access to **Azure Entra ID** (formerly *Azure Active Directory*)
- **A Microsoft 365 tenant** with **SharePoint Online** enabled
- **Admin permissions** to register applications and grant API permissions

> 💡 *You must be a tenant administrator to complete these steps successfully.*

---

## 2. Register an Application in Azure Entra

1. Sign in to the [Azure Portal](https://portal.azure.com).  
2. Go to **App registrations → New registration**.

   <img width="780" height="125" alt="Azure App registration navigation" src="https://github.com/user-attachments/assets/13f1d2b9-1950-4dc3-9359-c6e27f5cacf2" />

3. Provide the following details:
   - **Name:** `SharePointApp`
   - **Supported account types:** Typically *Accounts in this organizational directory only*
   - **Redirect URI:** Required for interactive sign-ins, e.g. `http://localhost:3000`

   <img width="655" height="494" alt="App registration fields" src="https://github.com/user-attachments/assets/f05ba361-41da-4735-8933-e3b955f8ebe3" />

4. Click **Register**.  
   After registration, note these values:

   - **Application (Client) ID**  
   - **Directory (Tenant) ID**

   <img width="592" height="152" alt="App registration overview showing IDs" src="https://github.com/user-attachments/assets/ad52b748-21a5-4779-b579-17d6e8626457" />

5. Configure Application Authentication

* Go to your app’s **Certificates & secrets** section.  
* Select **New client secret**.  
* Add a description and set an expiration period.  
* Copy the generated **secret value** immediately — it won’t be visible again.

   <img width="624" height="125" alt="Create new client secret" src="https://github.com/user-attachments/assets/814ee2a9-87c8-4061-a04d-62dc15de1e39" />

You should now have:

- **Client ID**
- **Tenant ID**
- **Client Secret**

> ⚠️ **Important:** Store your client secret securely — it cannot be retrieved later.

---

## 4. Assign Microsoft Graph API Permissions

1. Go to **API permissions → Add a permission**.  
2. Choose **Microsoft Graph** → **Application permissions**.  
3. Add:
   - `Files.ReadWrite.All`
   - `Sites.ReadWrite.All`

   <img width="624" height="522" alt="Adding Graph permissions" src="https://github.com/user-attachments/assets/b1b56dbb-80de-4f04-afcf-32d502db139b" />

4. Click **Grant admin consent** for your tenant.

   <img width="780" height="284" alt="Grant admin consent confirmation" src="https://github.com/user-attachments/assets/eac88928-7556-4a13-806d-03af68c9af56" />

> ✅ Once consent is granted, your app has permission to access SharePoint content via Microsoft Graph.

---

## ✅ Completion

🎉 You’ve successfully registered your Entra App!  
Keep your **Client ID**, **Tenant ID**, and **Secret Value** handy — you’ll need them in the next step.

---

➡️ [Configure Your SharePoint App in Business Central](Business-Central-Setup)
