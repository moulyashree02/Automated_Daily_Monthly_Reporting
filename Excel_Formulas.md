# Excel formula examples
Assuming the Excel table is named `OperationsData`:

- Total received: `=SUM(OperationsData[Items_Received])`
- Total completed: `=SUM(OperationsData[Items_Completed])`
- Total pending: `=SUM(OperationsData[Items_Pending])`
- Completion rate: `=IFERROR(SUM(OperationsData[Items_Completed])/SUM(OperationsData[Items_Received]),0)`
- Delayed records: `=COUNTIF(OperationsData[Processing_Status],"Delayed")`
- Distinct reporting dates (Microsoft 365): `=COUNTA(UNIQUE(OperationsData[Report_Date]))`

Format completion rate as Percentage. Check that received = completed + pending for each row.
