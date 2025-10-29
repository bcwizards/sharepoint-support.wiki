# 📂 SharePoint Location Setup

Once your **SharePoint App** is connected and authenticated in **Business Central**, the final step is to configure **SharePoint Locations**.  
This setup defines where files and documents will be stored or accessed within your SharePoint environment.

---

## 🧭 Step 1: Open the SharePoint Locations Page

In **Business Central**, use the search bar and look for **SharePoint Location Setup** or use the action on SharePoint Setup page.
The first time a page is opened the user will be presented with a prompt asking if they want to initialize default locations.

<img width="810" height="382" alt="image" src="https://github.com/user-attachments/assets/cb2039ae-dbf5-4965-82f2-9daba875f7e1" />

By clicking yes default locations will be inserted in the table and by doing so SharePoint will be activated in those areas.

<img width="1332" height="556" alt="image" src="https://github.com/user-attachments/assets/22301fb3-9161-4d41-a812-3e3b4feaae42" />


> 💡 *Each SharePoint Location represents a specific document library or folder that Business Central can interact with.*

---

## 🗂 Step 2: Define General Location Details

In the **General** section, complete the following fields:

- **Code** — A short, descriptive identifier for the SharePoint location (e.g., `FINANCE-DOCS` or `PROJECT-FILES`).
- **Description** — A meaningful name for the location (e.g., `Finance Department Documents`).
- **Base URL** — The root SharePoint site URL used for this location.  
  *(e.g., `https://yourcompany.sharepoint.com/sites/Finance`)*
- **Site** — The specific SharePoint subsite name, if applicable.  
  *(e.g., `Finance` or `Projects`)*
- **Document Library** — The document library where files will be stored.  
  *(e.g., `Shared Documents` or `Invoices`)*

> ⚠️ *Ensure the Base URL and Document Library match existing paths in SharePoint. Incorrect values will result in failed uploads or missing references.*

---

## 🔧 Step 3: Configure Folder Path (Optional)

If you want Business Central to store files in a specific folder structure within the library:

1. In the **Folder Path** field, specify the folder name or relative path.  
   *(e.g., `Invoices/2025` or `Projects/Completed`)*  
2. Business Central will automatically create the folder if it doesn’t exist.

> 💡 *Folder paths help organize content for different departments, projects, or processes.*

---

## 🧩 Step 4: Assign the Location to Business Central Records

Once your location is defined, associate it with relevant Business Central entities.

Examples include:

- **Customers** — To store customer-related files.  
- **Vendors** — For supplier documents.  
- **Jobs or Projects** — For shared project materials.  
- **Sales Orders** — For automatically saving order attachments.

> 🔗 *You can set a default SharePoint Location in Business Central setup pages, or select one directly on each record as needed.*

---

## 🧪 Step 5: Test the Location Connection

1. On the **SharePoint Locations** page, select your new location.  
2. Choose **Test Connection** from the ribbon.  
3. Wait for the confirmation message:
   - ✅ **Connection successful** — The location is valid and accessible.
   - ⚠️ **Connection failed** — Verify your Base URL, Site, and Library values.

> 💡 *If testing fails, confirm that the connected Azure App has permission to access the specified site and library.*

---

## ✅ Completion

🎉 You’ve successfully configured **SharePoint Locations** in **Business Central**!  
You can now store, access, and manage documents directly from your SharePoint environment.

---

➡️ [Verify SharePoint Permissions](Verify-Permissions)
