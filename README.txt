Seven Sages Brewing Company data model (Udacity Power BI Nanodegree, Project 1)
Ayobami Olanrewaju

Files
  Ayobami Olanrewaju - SSBC.pbix   The data model and report (data already loaded).
  Source Files\                    The original source files the model reads.

To refresh the data on another computer
  All queries read from one text parameter, SourceFolder. In Power BI Desktop open
  Transform data > Manage parameters, set SourceFolder to the full path of the
  "Source Files" folder on your computer (ending with a backslash), then click Refresh.

Model
  Fact table: Sales (all 12 monthly logs combined in Power Query).
  Dimensions: Customer, Product (product PDF merged with the CFO Metrics Tracker),
  Exchange Rate (daily USD to CAD), Date (built in Power Query, fiscal year starts October 1).
  Each dimension has a one-to-many relationship to Sales.

Report pages
  1. Sales and GPM
  2. Gross Profit and Unit Sales
  3. Product Type (extra)
  4. Seasonality (extra)
