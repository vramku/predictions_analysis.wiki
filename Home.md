Welcome to the predictions_analysis wiki!

Software requirements: [PackRat](https://github.com/vramku/predictions_analysis/tree/NYCT/packrat)and Windows OS

Step 1: Requirment DB SQL --> create_bus_table.sql

Step 2: Split file up to 700 MB that was collected from the generator steps ([File Split Name](https://github.com/vramku/predictions_analysis/blob/NYCT/import_and_cleanup.R#L32))

Step 3: import_and_cleanup.R output into a DB

Step 4: analysis_new.R  (requires data in database and run it until the end of line [L71](https://github.com/vramku/predictions_analysis/blob/NYCT/analysis_new.R#L71))


Step 5: View the output in Excel file


knowledge base:

(database has to be populated)
Visualizer.R --> outputs to excel
BusData.R (Vehicle or Route models)
-- Linear
-- Robust
-- Normalized
