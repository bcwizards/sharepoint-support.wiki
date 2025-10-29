# 📂 SharePoint Location Setup

Once your **SharePoint App** is connected and authenticated in **Business Central**, the final step is to configure **SharePoint Locations**.  
This setup defines where files and documents will be stored or accessed within your SharePoint environment.

---

## Open the SharePoint Locations Page

In **Business Central**, use the search bar and look for **SharePoint Location Setup** or use the action on SharePoint Setup page.
The first time a page is opened the user will be presented with a prompt asking if they want to initialize default locations.

<img style="width:60%;" alt="image" src="https://github.com/user-attachments/assets/cb2039ae-dbf5-4965-82f2-9daba875f7e1" />

By clicking yes default locations will be inserted in the table and by doing so SharePoint will be activated in those areas.

<img style="width:70%;" alt="locations" src="https://github.com/user-attachments/assets/b4e4f42b-f638-4b87-88df-39398cb2d9c1" />

> 💡 *Each SharePoint Location represents a specific document library or folder that Business Central can interact with.*

---

## Table and Reference Configuration

This section determines which Business Central table is associated with a given SharePoint location and how its folders are organized.

| Field | Description |
|--------|--------------|
| **Table Name** | Defines a source table for which to enable SharePoint |
| **Folder Name** | Defines the folder name created or used in SharePoint for this table (e.g., `Customers`, `Sales`). |
| **Subfolder Name** | Defines the caption of the subfolder field. |
| **Reference** | Defines the field caption associated with the reference field. |

Using these fields, administrators can define how folder structures are generated.  
For example, linking the *Customer* table with the “No.” field creates folders such as: Shared Documents/Customers/10000
If *Name* field is specified in the Reference and the Location Type is set to Entity then the path created will be: Shared Documents/Customers/10000 (Adatum Corp.)

---

## Parent Table Relationships

Parent-child relationships define how data from related tables are structured within SharePoint.  
This configuration is typically used when sub-entities (e.g., Sales Documents) must be organized under parent records (e.g., Customers).

| Field | Description |
|--------|-------------|
| **Parent Table Name** | Displays the caption of the parent table (e.g., `Customer` for `Sales Header` table). |
| **Parent Field** | Displays the caption of the parent field. (e.g., `Bill-to Customer No.`) |

This configuration supports folder hierarchies such as: Shared Documents/Customers/10000 (Adatum Corp.)/Sales/Document Number

---

## Site and Folder Settings

This section defines the SharePoint site and document library associated with the location.

| Field | Description |
|--------|-------------|
| **Location Type** | Specifies the type of location. Options include:<br>• **Entity** – For master data (e.g., Customers, Vendors).<br>• **Document** – For transactional data (e.g., Sales Orders, Invoices). |
| **Site Name** | The name of the SharePoint site where files are stored. (Optional - overwrites the site specified in SharePoint Setup) |
| **Shared Folder** | The name of the document library within the site (e.g., `Shared Documents`, `Invoices`). (Optional - overwrites the folder specified in SharePoint Setup) |

Each combination of **Site Name** and **Shared Folder** defines the physical destination where Business Central stores documents in SharePoint. Should be used if using multi-site setup in SharePoint.

---

➡️ [Conditional Setup](conditional-location-setup)
