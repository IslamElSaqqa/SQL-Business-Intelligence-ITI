# SSIS Lab 1 – SQL Server Integration Services (ITI)

## 📌 Overview
This project contains the implementation of multiple **SSIS (SQL Server Integration Services)** packages as part of Day 1 lab in the **SQL with Business Intelligence** course at ITI.

The lab focuses on building **ETL (Extract, Transform, Load)** workflows to move, transform, split, and merge data between databases and flat files.

---

## 🗄️ Environment Setup
- Source Database: `ITI DB`
- Target Database: `Test DB`
- Tools Used:
  - SQL Server
  - SQL Server Integration Services (SSIS)
  - Visual Studio

---

## 📦 Implemented Packages

### 🔹 1. Department Data Transfer
- Transferred `Department` data from **ITI DB** to **Test DB**.
- Used **SSIS Import/Export Wizard**.
- Applied **TRUNCATE TABLE** before loading data.

---

### 🔹 2. Student Data Export to File
- Exported student data:
  - `St_id`
  - `St_Fname`
  - `St_Lname`
  - `St_address`
- Output file: `Student.txt`
- Ensured:
  - Delimited format
  - Column headers included

---

### 🔹 3. Student Data Transformation Package
- Transferred data from **ITI DB** to **Test DB** with:
  - ✅ **Execute SQL Task** → Delete existing data if table exists
  - ✅ **Derived Column** → Merge first & last name into `Full Name`
  - ✅ **Database Backup** → Full backup for `Test DB`
  - ✅ **Error Handling** → Display message box on failure

---

### 🔹 4. Course Data Split Package
- Extracted course data with topic name
- Applied transformations:
  - **Sort Component** → Sort by `Crs_name` (Descending)
  - **Character Map** → Convert `Crs_name` to lowercase

#### 📂 Output Files:
- `File1.txt` → Courses with duration `< 30`
- `File2.txt` → Courses with duration `= 30`
- `File3.txt` → Courses with duration `> 30`

✔ All files include column headers.

---

### 🔹 5. File Merge Package
- Merged:
  - `File1.txt`
  - `File2.txt`

#### 🔄 Transformations Used:
- **Sort Component** → Sort by `Crs_name`
- **Merge Component** → Combine sorted inputs
- **Union All** → Alternative method for merging datasets

#### 📄 Output:
- `MergedFile.txt`

---

## 🔧 Key SSIS Components Used

- **OLE DB Source / Destination**
- **Flat File Source / Destination**
- **Execute SQL Task**
- **Derived Column Transformation**
- **Character Map Transformation**
- **Sort Transformation**
- **Conditional Split**
- **Merge**
- **Union All**

---

## 💡 Key Learnings

- Designing complete **ETL pipelines** using SSIS  
- Performing **data transformation** and cleansing  
- Splitting datasets dynamically using **Conditional Split**  
- Merging multiple data sources efficiently  
- Implementing **error handling and database backup strategies**  
- Working with both **databases and flat files**  

---

## 📸 Suggested Screenshots

Include the following for better documentation:
1. Control Flow of each package  
2. Data Flow transformations (Derived Column, Conditional Split, Merge)  
3. Sample output files (Student.txt, Course files)  
4. Execution results of SSIS packages  

---

## 🚀 Future Improvements
- Add logging for better monitoring  
- Automate package execution using SQL Server Agent  
- Enhance error handling with detailed reporting  

---

## 📬 Author
**Islam Ashraf Mahmoud**  
Full-Stack .NET Developer | SQL & Business Intelligence Trainee at ITI