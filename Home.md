# SSRS - New Report

README on how to create a new report in SSRS

## Table of Contents [0.0]

1. Getting Started [[1.0]](#1.0)
2. Creating a New Report [2.0]
3. Datasets [2.1]
4. Data Sources [2.2]
5. Parameters [2.3]
6. Tables [2.4]
7. Textboxes [2.5]
8. Styling [2.6]
9. Deployment [3.0]
10. Noted Bugs [[4.0]](#4.0)

## Getting Started [1.0]

1. Download VS2015 [here](https://www.visualstudio.com/vs/older-downloads/)
2. Clone the SSRS repo here
  * [CRM](https://github.com/aceindustries/CRM_SSRS)
  * [WOM](https://github.com/aceindustries/WOM_SSRS)
3. Download and install SSDT for VS2015 from [here](https://docs.microsoft.com/en-us/sql/ssdt/download-sql-server-data-tools-ssdt)
4. Open the .sln file in VS2015

## Creating a New Report [2.0]

1. With the solution open, right click the 'Reports' directory
2. Click 'Add New Report'
3. Follow the Wizard, when Selecting a Data Sources
  1. New Data Source named 'VMDBSRV3'
  2. Edit
  3. Type 'vmdbsrv3.aceworld.net' as Server Name 
  4. Authentication: SQL Server Authentication
    * User Name: sa
    * Password: acesqlrevres
  5. Select Data Source AceWOM2
  6. Okay >> Next
4. Paste your Query for the first data set in the text Box >> Next
5. Depending on the report, choose a layout. Usually Tabular is used >> Next
6. Set your report fields into it's basic layout, usually Shift click all fields, then click Details >> Next
7. Name the Report >> Finish

### Adding Additional Data Sets [2.1]

Tables in the report are specific to Datasets. To create a new Dataset:

1. Under the Report Data Window (usually on the left side of the screen) right click Datasets
2. Name the Dataset
3. Click 'Use dataset embedded in my report'
4. Select 'VMDBSRV3'
5. Paste your query.
6. Additional Fields and Options are found of the left side of the panel
7. When satisfied, click OK.

### Adding Additional Data Sources [2.2]

If for a particular reason another data source is needed, adding one is similar to adding a Data Set. To create a new Data Source:

1. Under the Report Data Window right click Data Sources
2. Name the Data Source 
3. Embedded Connection >> Edit
4. Server Name: 'vmdbsrv3.aceworld.net'
5. Authentication: SQL Server Authentication
  * User Name: sa
  * Password: acesqlrevres
6. Select a Database from the drop down
7. OK >> OK
8. Credentials can be edited in the Properties Window >> Credentials

### Adding Additional Parameters [2.3]

Parameters are automatically created by SSRS when a SQL query from a Data Set has a variable such as \@lastWeek or \@numberOfSalespeople. Parameters can be hardcoded with specific values, or can recieve their values from a Query. Default values can also be set. 
*NOTE: Using a declare statement within the Query will override any parameter values set by SSRS. DO NOT USE DECLARE Statements except for testing purposes*

To create additional Parameters:

1. Under the Report Data Window right click Parameters
  * Name: The name in the parameter, should match with the SQL Query. \@lastWeek would mean the Name is 'lastWeek'
  * Label: What the parameter shows up as for the user. i.e. 'Last Week' 
2. Configure the data types. Multiple values will require the SQL Query to compare with the 'IN' Operator rather than '='
3. If defining values by Query, a separate dataset will need to be created for the parameter.
4. OK

### Adding Additional Tables [2.4]

Some reports require multiple tables each with their own sets of data. A separate data set will need to be created for each table. 

To create additional tables:

1. Under the 'View' tab at the top of the screen, click 'Toolbox'
2. Click and drag a table over to the workspace.
3. Right click the top left corner of the table >> Tablix Properties
4. Configure the properties until satisfied >> OK

When editing the table, there will be two rows. A header row and a data row. The Data row will have references to items in the SELECT statement of the dataset. If an expression is needed, right click the cell >> Expression. SSRS uses their own language in these expressions. The docs can be found [here](https://docs.microsoft.com/en-us/sql/reporting-services/report-design/expressions-report-builder-and-ssrs)

### Adding Additional Text Boxes [2.5]
 
Textboxes are mostly used to categorize tables for the user. Usually they have static values, but you can provide expressions for them to take in specific data from a dataset, i.e. a date or week number if need be. Expression docs can be found [here](https://docs.microsoft.com/en-us/sql/reporting-services/report-design/expressions-report-builder-and-ssrs)

To create additional textboxes:

1. Under 'View' tab at the top of the screen, click 'Toolbox'
2. Click and drag the textbox over to the workspace.
3. Set the static value or expression

### Styling [2.6]

Styling in SSRS is simple and rudimentary, if anything. It styles almost exactly the same as Excel/Word. Highlight various texts, change foreground/background colors, fonts, and text sizing. Styles can be applied via expression too. 

## Deployment [3.0]

To deploy a finished report, in the solutions window right click the report >> Deploy.

## Noted Bugs [4.0]

* When previewing a report, the data can be cached and thus not change even if styles/queries have been changed. To remove the caching, delete the REPORTNAME.rdl.data file.
