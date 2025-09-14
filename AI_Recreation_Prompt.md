# AI Recreation Prompt: Power BI Healthcare Analytics Demo Workspace

## **Objective**
Create a complete Power BI healthcare analytics demo workspace for healthcare organizations. The demo should showcase data quality issues, Power Query transformations, star schema modeling, and healthcare analytics visualizations.

## **Required File Structure**
Create the following files in C:\Repos\Copilot-Claude-PowerBI-Desktop-Demo\:

`
Copilot-Claude-PowerBI-Desktop-Demo/
├── dim_patients.csv
├── dim_providers.csv
├── dim_departments.csv
├── dim_procedures.csv
├── dim_date.csv
├── fact_patient_visits.csv
├── Healthcare_Analytics_Demo.pbip/
│   ├── Healthcare_Analytics_Demo.pbip
│   └── Healthcare_Analytics_Demo.SemanticModel/
│       └── model.tmdl
├── PowerBI_Setup_Instructions.md
└── Power_BI_Demo_Instructions.md
`

## **CSV File Specifications**

### **1. dim_patients.csv (15 rows + header)**
Columns: PatientID, FirstName, LastName, DateOfBirth, Gender, PhoneNumber, Email, Address

**Required Data Quality Issues:**
- Row 2: "mary" and "JOHNSON" (inconsistent capitalization)
- Row 8: "lisa" and "anderson" (inconsistent capitalization)  
- Row 13: "ryan" and "harris" (inconsistent capitalization)
- Row 8: Gender as lowercase "f" instead of "F"
- Row 10: Missing address field
- Row 14: Missing email field
- Phone numbers in multiple formats: (555) 123-4567, 555-234-5678, 555.345.6789

### **2. dim_providers.csv (15 rows + header)**
Columns: ProviderID, ProviderName, Specialty, LicenseNumber, DepartmentID

**Required Data Quality Issues:**
- Row 2: "Dr. michael brown" (should be "Dr. Michael Brown")
- Row 7: "Dr. MELISSA ANDERSON" (should be "Dr. Melissa Anderson")
- Row 13: "nurse practitioner susan lee" (should be "Nurse Practitioner Susan Lee")
- Row 8: Missing LicenseNumber for Dr. James Thompson
- Include specialties: Cardiology, Emergency Medicine, Orthopedics, Neurology, Family Medicine

### **3. dim_departments.csv (15 rows + header)**
Columns: DepartmentID, DepartmentName, Floor, Manager

**Required Data Quality Issues:**
- Row 6: "neurology" (should be "Neurology")
- Row 7: "MELISSA ANDERSON" in Manager field
- Row 13: Missing Floor information for Family Medicine
- Include departments: Emergency, Cardiology, Orthopedics, Neurology, Family Medicine, ICU, Surgery

### **4. dim_procedures.csv (20 rows + header)**
Columns: ProcedureID, ProcedureName, ProcedureCode, BaseCost

**Required Data Quality Issues:**
- Row 6: "colonoscopy" (should be "Colonoscopy")
- Row 12: "MAMMOGRAPHY" (should be "Mammography")
- Row 18: "hip replacement" (should be "Hip Replacement")
- Include procedures: X-Ray, Blood Test, MRI, CT Scan, Surgery, Consultation

### **5. dim_date.csv (365 rows for 2024 + header)**
Columns: DateKey, FullDate, Year, Month, MonthName, Quarter, DayOfWeek, DayName
Generate full year 2024 date dimension.

### **6. fact_patient_visits.csv (25 rows + header)**
Columns: VisitID, PatientID, ProviderID, DepartmentID, ProcedureID, VisitDate, ChargAmount, PaidAmount, InsuranceType, PatientSatisfactionScore

**Required Data Quality Issues:**
- Row 4: Missing PaidAmount (should be null/empty)
- InsuranceTypes: Medicare, Medicaid, Private, Uninsured
- ChargAmounts ranging from  to ,000
- PatientSatisfactionScore: 1-5 scale
- VisitDates: January-March 2024

**Target Analytics:**
- Total Revenue: ~,435
- Outstanding Balance: ~,358
- Average Satisfaction: ~4.3/5.0
- Total Visits: 25

## **Power BI Project (.pbip) Requirements - CRITICAL TECHNICAL DETAILS**

### **IMPORTANT: Power BI Project Structure Must Follow This EXACT Pattern:**

**✅ CORRECT Structure (Working):**
```
Copilot-Claude-PowerBI-Desktop-Demo/
├── Healthcare_Analytics_Demo.pbip (SINGLE FILE, not folder)
├── Healthcare_Analytics_Demo.Report/ (SEPARATE FOLDER)
│   ├── .platform
│   ├── .pbi/
│   │   └── localSettings.json
│   └── definition.pbir
└── Healthcare_Analytics_Demo.SemanticModel/ (SEPARATE FOLDER)
    ├── .platform  
    ├── .pbi/
    ├── definition.pbism
    └── definition/
        └── model.tmdl
```

**❌ INCORRECT Structure (Causes Schema Errors):**
```
Healthcare_Analytics_Demo.pbip/ (folder containing everything) ← WRONG!
```

### **File Content Requirements:**

#### **1. Healthcare_Analytics_Demo.pbip (Single File)**
```json
{
  "$schema": "https://developer.microsoft.com/json-schemas/fabric/pbip/pbipProperties/1.0.0/schema.json",
  "version": "1.0",
  "artifacts": [
    {
      "report": {
        "path": "Healthcare_Analytics_Demo.Report"
      }
    }
  ],
  "settings": {
    "enableAutoRecovery": true
  }
}
```

**CRITICAL: Do NOT include semanticModel artifact in main .pbip file - this causes schema validation errors!**

#### **2. Healthcare_Analytics_Demo.Report/.platform**
```json
{
  "$schema": "https://developer.microsoft.com/json-schemas/fabric/gitIntegration/platformProperties/2.0.0/schema.json",
  "metadata": {
    "type": "Report",
    "displayName": "Copilot-Claude-PowerBI-Desktop-Demo"
  },
  "config": {
    "version": "2.0",
    "logicalId": "00000000-0000-0000-0000-000000000001"
  }
}
```

#### **3. Healthcare_Analytics_Demo.Report/definition.pbir**
```json
{
  "$schema": "https://developer.microsoft.com/json-schemas/fabric/item/report/definitionProperties/2.0.0/schema.json",
  "version": "4.0",
  "datasetReference": {
    "byPath": {
      "path": "../Healthcare_Analytics_Demo.SemanticModel"
    }
  }
}
```

**CRITICAL: The report links to semantic model via datasetReference.byPath, not through main .pbip artifacts!**

#### **4. Healthcare_Analytics_Demo.SemanticModel/.platform**
```json
{
  "$schema": "https://developer.microsoft.com/json-schemas/fabric/gitIntegration/platformProperties/2.0.0/schema.json",
  "metadata": {
    "type": "SemanticModel",
    "displayName": "Copilot-Claude-PowerBI-Desktop-Demo"
  },
  "config": {
    "version": "2.0",
    "logicalId": "00000000-0000-0000-0000-000000000002"
  }
}
```

#### **5. Healthcare_Analytics_Demo.SemanticModel/definition.pbism**
```json
{
  "$schema": "https://developer.microsoft.com/json-schemas/fabric/item/semanticModel/definitionProperties/1.0.0/schema.json",
  "version": "4.2",
  "settings": {}
}
```

#### **6. Healthcare_Analytics_Demo.Report/.pbi/localSettings.json**
```json
{}
```

### **TMDL Model File Critical Requirements (model.tmdl)**

#### **Model Header (Required for Data Loading):**
```tmdl
model Model
  culture: en-US
  defaultPowerBIDataSourceVersion: powerBI_V3
  sourceQueryCulture: en-US
  dataAccessOptions
    legacyRedirects
    returnErrorValuesAsNull
```

**CRITICAL: Include dataAccessOptions, legacyRedirects, and returnErrorValuesAsNull to prevent "Working on it" loading issues!**

#### **Data Source Paths:**
- Use RELATIVE paths for CSV files: `"dim_patients.csv"` 
- NOT absolute paths: `"C:\Repos\Copilot-Claude-PowerBI-Desktop-Demo\dim_patients.csv"`
- Power BI will resolve relative paths from the project directory

**Example Partition Source:**
```tmdl
partition dim_patients
  mode: import
  source =
    let
        Source = Csv.Document(File.Contents("dim_patients.csv"), [Delimiter=",", Encoding=65001]),
        Headers = Table.PromoteHeaders(Source),
        Types = Table.TransformColumnTypes(Headers, {
            {"PatientID", type text}, 
            {"FirstName", type text}
        })
    in
        Types
```

### **Main Project File (Healthcare_Analytics_Demo.pbip)**
JSON format with:
- Type: "PBIP"
- Version: "1.0"
- SemanticModel reference to subfolder

### **TMDL Model File (model.tmdl)**
Must include:

**Tables with Power Query M scripts:**
- All 6 CSV tables with absolute file path references to C:\Repos\Copilot-Claude-PowerBI-Desktop-Demo\
- Data transformations embedded in M scripts:
  - Text.Proper() for name standardization
  - Phone number formatting to (XXX) XXX-XXXX
  - Replace "f" with "F" in gender
  - Outstanding balance calculation: ChargAmount - PaidAmount
  - Missing license flag: if LicenseNumber = null then "YES" else "NO"

**Relationships:**
- fact_patient_visits[PatientID] → dim_patients[PatientID] (many-to-one)
- fact_patient_visits[ProviderID] → dim_providers[ProviderID] (many-to-one)
- fact_patient_visits[DepartmentID] → dim_departments[DepartmentID] (many-to-one)
- fact_patient_visits[ProcedureID] → dim_procedures[ProcedureID] (many-to-one)
- fact_patient_visits[VisitDate] → dim_date[FullDate] (many-to-one)

## **Documentation Requirements**

### **PowerBI_Setup_Instructions.md**
Include:
- Quick start: "Open Healthcare_Analytics_Demo.pbip\Healthcare_Analytics_Demo.pbip"
- Alternative manual setup steps
- File structure overview
- Troubleshooting section
- Requirements: Power BI Desktop

### **Power_BI_Demo_Instructions.md**
Include:
- Two demo options: Live Build vs Pre-Built presentation
- Live demo preparation checklist with timing (40 minutes total)
- Ready-to-use Power Query formulas
- Detailed data quality issues by table
- Healthcare KPIs and talking points for healthcare organizations
- Star schema explanation
- Business value propositions for healthcare analytics

## **Demo Talking Points**

### **Healthcare Organization Benefits:**
- **Data Quality Improvement**: "See how Power BI transforms messy healthcare data into reliable analytics"
- **Compliance Monitoring**: "Track provider licenses and regulatory requirements automatically"
- **Financial Insights**: "Monitor revenue streams, outstanding balances, and payment patterns"
- **Quality Assurance**: "Analyze patient satisfaction across departments and providers"
- **Operational Efficiency**: "Identify high-performing departments and optimization opportunities"

### **Business Value Propositions:**
- Reduce manual data cleaning effort by 80%
- Improve regulatory compliance through automated monitoring
- Enable real-time financial tracking and forecasting
- Enhance patient experience through satisfaction analytics
- Support data-driven decision making across the organization

## **Success Criteria**
The completed workspace should:
1. ✅ Open successfully in Power BI Desktop
2. ✅ Load all data with transformations applied
3. ✅ Display star schema relationships in model view
4. ✅ Show healthcare KPIs matching target values
5. ✅ Enable live demo rebuild from CSV files
6. ✅ Demonstrate data quality improvement through Power Query
7. ✅ Support 40-minute healthcare analytics presentation

## **Context & Purpose**
This demo is designed for healthcare organizations to showcase:
- Real-world healthcare data challenges and solutions
- Power BI's data transformation and analytics capabilities
- Compliance and quality reporting for healthcare
- Star schema best practices for healthcare analytics
- Self-service BI empowering healthcare professionals

**Demo Style:** Interactive live build where presenter recreates the solution from scratch while audience watches, demonstrating Power BI capabilities and healthcare analytics best practices in real-time.

**Target Audience:** Healthcare IT professionals, data analysts, department managers, and executives interested in healthcare analytics solutions.

---

## **TROUBLESHOOTING GUIDE - Common Power BI Recreation Issues**

### **Issue 1: "Property 'semanticModel' has not been defined"**
**Cause:** Including semanticModel artifact in main .pbip file
**Solution:** Remove semanticModel from .pbip artifacts array - only include report artifact
**Working .pbip content:** See structure above with only report artifact

### **Issue 2: "Required artifact is missing in definition.pbir"**
**Cause:** Wrong report definition file format
**Solution:** Use definition.pbir (not report.json) with datasetReference structure

### **Issue 3: Power BI stuck on "Working on it"**  
**Cause:** Data loading issues from absolute paths or missing error handling
**Solutions:**
- Use relative CSV paths: `"dim_patients.csv"` not full paths
- Add dataAccessOptions in model header:
  ```tmdl
  dataAccessOptions
    legacyRedirects
    returnErrorValuesAsNull
  ```
- Ensure all CSV files exist in project root directory

### **Issue 4: Schema validation errors**
**Cause:** Incorrect folder structure (folder-based .pbip instead of file-based)
**Solution:** 
- .pbip must be single FILE, not folder
- Report and SemanticModel must be separate folders
- Each needs .platform file with correct schema URLs

### **Issue 5: Model.tmdl syntax errors**
**Cause:** Missing required model properties or malformed TMDL
**Solution:** Include required header:
```tmdl
model Model
  culture: en-US
  defaultPowerBIDataSourceVersion: powerBI_V3
  sourceQueryCulture: en-US
  dataAccessOptions
    legacyRedirects
    returnErrorValuesAsNull
```

### **Success Indicators:**
✅ Power BI Desktop opens project without errors
✅ All tables load data successfully  
✅ Model view shows star schema relationships
✅ No "Working on it" loading delays
✅ Data transformations applied correctly

### **Recreation Checklist:**
1. ☐ Create single .pbip FILE (not folder)
2. ☐ Create separate Report and SemanticModel folders
3. ☐ Add .platform files to both folders
4. ☐ Use definition.pbir with datasetReference
5. ☐ Include dataAccessOptions in model.tmdl header
6. ☐ Use relative paths for CSV files
7. ☐ Verify all CSV files exist in root directory
8. ☐ Test opening in Power BI Desktop
