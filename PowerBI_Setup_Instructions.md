# Power BI Healthcare Analytics Demo - Setup Instructions

## **🚀 Quick Start**
Your Power BI project is ready! Simply open:
**Healthcare_Analytics_Demo.pbip\Healthcare_Analytics_Demo.pbip**

## **📋 Requirements**
- **Power BI Desktop** (latest version recommended)
- **Windows 10/11** or **Windows Server 2016+**
- **CSV files** in the same directory as the .pbip file

## **⚡ Quick Setup (Recommended)**

### **Option 1: Direct Open**
1. **Navigate to**: C:\Repos\Copilot-Claude-PowerBI-Desktop-Demo\
2. **Double-click**: Healthcare_Analytics_Demo.pbip\Healthcare_Analytics_Demo.pbip
3. **Power BI Desktop** will open with the complete healthcare analytics solution
4. **Data will load automatically** with all transformations applied

✅ **That's it!** Your healthcare demo is ready with:
- Clean, transformed healthcare data
- Star schema relationships
- Healthcare KPIs and analytics

---

## **🔧 Alternative Manual Setup**

If the direct open doesn't work, follow these steps:

### **Step 1: Import CSV Files**
1. **Open Power BI Desktop**
2. **Get Data > Text/CSV**
3. **Import each file** in this order:
   - dim_patients.csv
   - dim_providers.csv 
   - dim_departments.csv
   - dim_procedures.csv
   - dim_date.csv
   - act_patient_visits.csv

### **Step 2: Apply Data Transformations**
For each table, apply these Power Query transformations:

#### **dim_patients:**
- FirstName & LastName: Transform > Format > Proper Case
- Gender: Replace Values > "f" → "F"
- Phone: Custom column to format as (XXX) XXX-XXXX

#### **dim_providers:**
- ProviderName: Transform > Format > Proper Case
- Add column: Missing_License = if [LicenseNumber] = null then "YES" else "NO"

#### **dim_departments:**
- DepartmentName & Manager: Transform > Format > Proper Case

#### **dim_procedures:**
- ProcedureName: Transform > Format > Proper Case

#### **fact_patient_visits:**
- Add column: Outstanding_Balance = [ChargAmount] - [PaidAmount]
- Add column: Payment_Status (conditional logic for payment categories)
- Add column: Revenue_Category (Low/Medium/High value categorization)

### **Step 3: Create Relationships**
In **Model View**, create these relationships:
- act_patient_visits[PatientID] → dim_patients[PatientID]
- act_patient_visits[ProviderID] → dim_providers[ProviderID]
- act_patient_visits[DepartmentID] → dim_departments[DepartmentID]
- act_patient_visits[ProcedureID] → dim_procedures[ProcedureID]
- act_patient_visits[VisitDate] → dim_date[FullDate]

---

## **📊 Expected Results**

After setup, you should see:

### **Data Quality Improvements:**
- ✅ **Names properly capitalized**: "mary" → "Mary"
- ✅ **Phone numbers standardized**: "555.123.4567" → "(555) 123-4567"
- ✅ **Missing licenses flagged**: Empty license → "YES" in Missing_License column
- ✅ **Medical terms standardized**: "colonoscopy" → "Colonoscopy"

### **Key Healthcare Metrics:**
- **Total Revenue**: ~,435
- **Outstanding Balance**: ~,358  
- **Average Patient Satisfaction**: ~4.3/5.0
- **Total Patient Visits**: 25

### **Star Schema Structure:**
- **Central Fact Table**: Patient Visits (25 rows)
- **5 Dimension Tables**: Patients, Providers, Departments, Procedures, Date
- **Clean Relationships**: One-to-many from dimensions to facts

---

## **📁 File Structure Overview**

`
C:\Repos\Copilot-Claude-PowerBI-Desktop-Demo\
├── 📄 dim_patients.csv (15 patient records)
├── 📄 dim_providers.csv (15 healthcare providers)  
├── 📄 dim_departments.csv (15 hospital departments)
├── 📄 dim_procedures.csv (20 medical procedures)
├── 📄 dim_date.csv (365 days for 2024)
├── 📄 fact_patient_visits.csv (25 visit records)
├── 📂 Healthcare_Analytics_Demo.pbip/
│   ├── 📄 Healthcare_Analytics_Demo.pbip (main project file)
│   └── 📂 Copilot-Claude-PowerBI-Desktop-Demo.SemanticModel/
│       └── 📄 model.tmdl (data model & transformations)
├── 📄 PowerBI_Setup_Instructions.md (this file)
└── 📄 Power_BI_Demo_Instructions.md (demo guidance)
`

---

## **🔧 Troubleshooting**

### **File Path Issues:**
- **Problem**: "File not found" errors
- **Solution**: Ensure all CSV files are in C:\Repos\Copilot-Claude-PowerBI-Desktop-Demo\
- **Alternative**: Update file paths in Power Query to match your directory

### **Data Load Errors:**
- **Problem**: Tables don't load properly
- **Solution**: Check CSV files open correctly in text editor/Excel
- **Verify**: File encoding is UTF-8

### **Relationship Errors:**
- **Problem**: Can't create relationships
- **Solution**: Ensure data types match (all IDs should be text)
- **Check**: No duplicate values in dimension key columns

### **Performance Issues:**
- **Problem**: Slow loading or refresh
- **Solution**: Close other applications during data refresh
- **Alternative**: Use smaller date range if needed

---

## **💡 Tips for Success**

### **Before Opening:**
- ✅ **Close other Power BI files** to avoid conflicts
- ✅ **Ensure adequate disk space** (at least 1GB free)
- ✅ **Update Power BI Desktop** to latest version

### **During Demo:**
- ✅ **Test data refresh** before presenting
- ✅ **Have backup PBIX** file ready
- ✅ **Practice navigation** between data view, model view, and report view

### **File Management:**
- ✅ **Keep CSV files** in same directory as .pbip
- ✅ **Don't move files** after creating relationships
- ✅ **Save frequently** during modifications

---

*This healthcare analytics solution demonstrates Power BI's data transformation capabilities and provides a foundation for healthcare organization reporting and analytics.*
