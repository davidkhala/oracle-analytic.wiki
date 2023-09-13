# Features
Features under Preview
- To enable them, go to `Console` -- `System settings` -- `Preview` section

As of 2022.11
- Generic Rest Connector
- Excel Export
- Semantic Modeler



## Connect Data source
- [Rest API](https://blogs.oracle.com/analytics/post/connect-oracle-analytics-to-rest-api-data-sources)
- [JDBC to local data source](https://docs.oracle.com/en/cloud/paas/analytics-cloud/acsds/connect-remote-data-using-generic-jdbc.html#GUID-93DD9541-37A8-4947-AF3E-BDF1E108A678)
  - You can't use generic JDBC connections for local data sources. It means internet JDBC is not allowed without Remote Data Gateway(RDG). Disable of RDG will automatically hide existing JDBC connection
- OCI query service: A new option to connect flat files in Object Storage from OAC
  - reuse ADB adapter with username `project`
- If you want data modelers to be able to use these connection details, check **System connection**
- Data source cache control
  - In Dataset view -> Choose the table -> Click button at top-right "Edit Definition" -> "Data Access"数据访问 to "Live" 实时 | "Automatic Caching"

## OCI service Integration
[OCI Vision](https://docs.oracle.com/en/cloud/paas/analytics-cloud/acubi/integrate-oracle-analytics-cloud-oci-vision.html#GUID-DD87FD38-176B-4D0C-83B1-8106263DAC98)
- Setup
  - Mandate to create new API key and import the copied public key back to identity. You cannot reuse existing API key

## OAC API
[Help Center](https://docs.oracle.com/en/cloud/paas/analytics-cloud/acapi/index.html)

[Analytics Client Tool for OAC](https://www.oracle.com/middleware/technologies/oac-tools-downloads.html#)
## Data Preparation
Data Set
- Exclude a column 
  - Option: exclude before loading (useful when a column will crash OAC profiling process)
  - Option: Delete/Hide Column after loading
- [Data quality insights](https://docs.oracle.com/en/cloud/paas/analytics-cloud/tutorial-data-quality_insights/index.html)

# Security 
## User Access
Share in OAC instance level
- Menu item `Console` -> `Users and Roles` -> Find the target user -> Grant role `DV Consumer` and `DV Content Author`
Share the workbook

Share the workbook folder
## Private Access Channel (PAC)
Private Access Channel is recommended by Oracle for new connections to private data sources. 
- [A-Team Series](https://www.ateam-oracle.com/post/oracle-analytics-private-access-channel-series)
- [Help Center:Connect to Private Data Sources](https://docs.oracle.com/en/cloud/paas/analytics-cloud/acoci/manage-service-access-and-security.html#GUID-4DF3B518-2D7B-4C37-B4C8-3F35D68372F6)
![image](https://user-images.githubusercontent.com/7227589/197136528-cbf4e83c-7b28-4d2b-8b9d-ef4de2c65599.png)

### [Remote Data Gateway (RDG)](https://github.com/davidkhala/oracle-analytic/wiki/Remote-Data-Gateway-(RDG))

## Portable, backup and recovery
### Data Visualization Portable
DV Export
  - In DV console, Click to top-right button Export -> "File" -> Powerpoint, PDF or Image format suupported ![image](https://user-images.githubusercontent.com/7227589/197160171-c1b002da-c475-4d05-ac33-76208175cdf2.png)

Workbook Export
- You can export/import a Workbook as a .dva file 
![image](https://user-images.githubusercontent.com/7227589/197537171-1e85fd15-e0c0-4d38-b15c-d6f9b756726b.png)

### Report and Analyses (Classic) Portable

You can export analyses results to various formats, including data and formatting in
- Microsoft Office Excel
- Adobe PDF
- CSV formats, 
- various data-only formats (that is, with no formatting).


# Price note
- Uploaded files to internal Object Storage will charge fee

Named User Plus (NUP) option
- NUP cannot be configured as BYOL
- Minimum NUP is 10
- The actual OCPU assigned for NUP option is limited to 4 OCPU

OCPU option
- Not scalable shapes
  - 1 OCPU for non-production
  - 16/24/36/52 OCPUs
- Scalable shapes:
  - 2 - 8 OCPUs scale to 8 OCPUs
  - 10 - 12 OCPUs scale to 12 OCPUs

# Limitation
- [Row limit per provisioned OCPU](https://docs.oracle.com/en/cloud/paas/analytics-cloud/acsom/create-services-oracle-analytics-cloud.html#GUID-164D8568-9AE3-4A74-9F1A-0D87B78713C9)
- File-based dataset
  - File size up to 250MB
  - Up to 250 Data columns
- Explain
  - 请在唯一值数量少于 100 个的数据上重试
- Data source schema change cannot be refresh
  - Sometime, try to clear cache of your browser

Unsupported features
- guest access
  - In OAS, report (Analytics Publisher) can be access by user without login in guest folder.
  - Guest access is not supported with SSO. So it exlude Analytic Cloud

