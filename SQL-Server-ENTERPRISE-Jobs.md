# SQL Server Enterprise Jobs

The Enterprise Jobs are structure into two formats, a Daily job and a Monthly Job. When creating a new job for the Enterprise Data Warehouse, See Template to understand the structure for the Stored Procedure. Once the Stored Procedure has been created, it's time to add it as a step within the Daily or Monthly. If a Stored Procedure has not created, follow the steps listed [here](https://github.com/romerogarza/ReportingandAnalytics-DW/wiki/Stored-Procedure-Template).

The Enterprise Data Warehouse lives within the `Librarian` Server. Within the SQL Server Agent, 
* Right click `ENTERPRISE_DAILY_UPDATE` and select `Properties`
* Select `New`
* Enter the Name of the table
* Select the `Enterprise` database.
* Add the following query to the Command: `EXEC cerner.ORGANIZATION_UPDATE` replace with your new Stored Procedure.
* Select `Advanced` of the left-hand pane
* * On Success Action select `Go to the next Step`
* * On Failure Action select `Go to the next Step`
* Select `Okay`
* Move your new step above the `Snap Shot Daily` Step
* Lastly, go back into your step you just created, select `Advanced`, and add `NKCH\LibrarianSQLSvc` to "Run as User"
* Select Okay, then Okay again
