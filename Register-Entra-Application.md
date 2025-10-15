# 🪣 SharePoint App Registration Guide

## 1. Prerequisites

Before starting, ensure you have:

- An **Azure subscription** with access to **Azure Entra ID (formerly Azure Active Directory)**  
- A **Microsoft 365 tenant** with **SharePoint Online** enabled  
- **Admin permissions** to register applications and grant API permissions  

---

## 2. Register an Application in Azure Entra

1. Sign in to the [Azure Portal](https://portal.azure.com)  
2. Navigate to **App registrations → New registration**
<img width="780" height="125" alt="Picture1" src="https://github.com/user-attachments/assets/13f1d2b9-1950-4dc3-9359-c6e27f5cacf2" />

3. Provide the following details:
   - **Name:** e.g., `SharePointApp`
   - **Supported account types:** Choose based on your scenario (typically *Accounts in this organizational directory only*)
   - **Redirect URI:** Add a URI if your app requires interactive sign-in (e.g., `http://localhost:3000` for testing)
<img width="655" height="494" alt="Picture2" src="https://github.com/user-attachments/assets/f05ba361-41da-4735-8933-e3b955f8ebe3" />

4. Click **Register**

After registration, note down the following values:
- **Application (client) ID**
- **Directory (tenant) ID**
<img width="592" height="152" alt="Picture3" src="https://github.com/user-attachments/assets/ad52b748-21a5-4779-b579-17d6e8626457" />

---

## 3. Configure Application Authentication

### 3.1 Add a Client Secret (for App-Only Authentication)

1. Go to your app’s **Certificates & secrets** section  
2. Click **New client secret**  
3. Add a description and set an expiration period  
4. Copy the generated **secret value** immediately (you will not be able to view it again)
<img width="624" height="125" alt="Picture4" src="https://github.com/user-attachments/assets/814ee2a9-87c8-4061-a04d-62dc15de1e39" />

You should now have the following:
- **Client ID**
- **Tenant ID**
- **Client Secret**

---

## 4. Assign Microsoft Graph API Permissions

1. Navigate to **API permissions → Add a permission**  
2. Select **Microsoft Graph**  
3. Choose permissions according to your needs:
   - For **app-only (daemon/service)** apps, select **Application permissions**
   - Add:
     - `Sites.Read.All`
     - `Sites.ReadWrite.All`
<img width="624" height="522" alt="Picture5" src="https://github.com/user-attachments/assets/b1b56dbb-80de-4f04-afcf-32d502db139b" />

4. After adding, click **Grant admin consent** for the tenant
<img width="780" height="284" alt="Picture6" src="https://github.com/user-attachments/assets/eac88928-7556-4a13-806d-03af68c9af56" />

---

## 5. Configure Business Central SharePoint Setup

1. Open the **SharePoint Setup** page in **Business Central**  
2. Fill in the following fields using values from your Azure App Registration:
   - **Client ID**
   - **Client Secret**
   - **Tenant ID** (hidden by default — only required for on-prem installations or when the Business Central tenant ID differs from the Azure App Registration)
<img width="780" height="321" alt="Picture7" src="https://github.com/user-attachments/assets/92045152-62e2-4d97-b9b8-1ee2f7ceb79e" />

---

✅ **You’ve successfully registered and configured your SharePoint App!**
