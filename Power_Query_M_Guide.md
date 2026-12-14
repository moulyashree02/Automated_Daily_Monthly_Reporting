# Power Query workflow
1. In Excel, select Data > Get Data > From Text/CSV and load `operations_raw.csv`.
2. Promote headers and set data types: Report_Date = Date; item counts = Whole Number; text fields = Text.
3. Remove blank Record_ID rows and remove duplicate Record_ID values.
4. Add a custom column `Pending_Check` with logic to flag rows where Items_Received is not equal to Items_Completed + Items_Pending.
5. Group by Report_Date and Department to sum Items_Received, Items_Completed and Items_Pending.
6. Load the cleaned detail and grouped summary to separate worksheets.
7. Use Refresh All and record the actual elapsed time in the time-measurement template.
