# HI642 Case Study 2 – Advanced HCAHPS Data Engineering and SQL Development

## Overview
This project builds upon a previously designed HCAHPS database by transforming raw CMS Hospital Compare data into a structured, query-ready relational database. The work includes consolidating multi-release datasets, implementing relational schema components, developing reusable SQL functions, and creating automated analytical views.

The dataset used is the CMS HCAHPS (Hospital Consumer Assessment of Healthcare Providers and Systems) data from Hospital Compare.

## Objectives
- Consolidate raw healthcare datasets across multiple release periods
- Implement relational database schema based on ERD design
- Develop reusable SQL components (functions and stored procedures)
- Create analytical views to support healthcare performance analysis
- Identify trends in patient experience metrics across time

## Tools Used
- SQL Server Management Studio (SSMS)
- SQL (DDL, DML, functions, stored procedures)
- CMS HCAHPS datasets (instructor-provided)

## Key Components of the Project

### Data Consolidation and Transformation
- Combined multiple HCAHPS release tables into unified raw tables:
  - HCAHPS_Hospital_RAW  
  - HCAHPS_State_RAW  
  - HCAHPS_National_RAW  
- Added and standardized Release_Date across datasets to support longitudinal analysis 
- Ensured consistency across datasets with varying schemas and formats  

### Relational Database Implementation
- Created normalized tables based on prior ERD design  
- Implemented primary keys, foreign keys, and constraints  
- Structured data to support provider-level, state-level, and national-level analysis  
- ERD includes entities such as Provider, Measure, State, and Measure Results 

### User-Defined Function Development
- Created `funcPickIdentifiedStrings` to extract text between delimiters  
- Designed to handle multiple string formats (including directional quotation marks)  
- Demonstrates string parsing and reusable logic in SQL  

### Stored Procedure and View Automation
- Developed stored procedure `spCreateViewsForCS4` to dynamically create analytical views  
- Generated views to:
  - List unique HCAHPS questions  
  - Track changes in survey questions over time  
  - Identify participating providers  
  - Analyze performance trends across measure date ranges  

### Analytical Query Development
- Compared HCAHPS Answer Percent across time periods  
- Created logic to determine performance changes (increase vs no increase)  
- Aggregated results to identify:
  - High-performing and low-performing providers  
  - Trends across measures and states  
- Supported basic performance insights using SQL-based analysis  

## Key Skills Demonstrated
- Advanced SQL development (functions, stored procedures)
- Data transformation and consolidation
- Longitudinal healthcare data analysis
- Relational database implementation
- Query optimization and automation
- Healthcare data analytics (HCAHPS)
- Problem-solving with inconsistent real-world datasets

## Files Included
- HI642_CaseStudy2_Deliverable1.pdf – ERD and database design
- HI642_CaseStudy2_Deliverable2.pdf – SQL logic, functions, and analysis
- HI642_CaseStudy2_Instructions.docx – Assignment instructions (instructor-provided)

## Additional Files (Hosted Externally)

Due to GitHub file size limitations, some files are stored in Google Drive:

- Supporting Files (ZIP): Includes raw HCAHPS datasets (instructor-provided)  
  [Download Here](https://drive.google.com/file/d/14yDk3QfUlxV5el_X35LnuwiO65aJ0FaZ/view?usp=drive_link)
- Deliverable 3 (ZIP): Backup file of SSMS database
  [Download Here](https://drive.google.com/file/d/1IhFtLMTiyTSLt-edS_33mB6CDA907fnz/view?usp=drive_link)
