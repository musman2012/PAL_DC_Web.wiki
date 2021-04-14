# Data Format - How data would be read from the IoT Devices
Each of the data types (Mi Weigh, Production, Engineering) will have its own format and data transfer layer will expect the data to be written in a specific format which will be described below. All the data source files **MUST** have .log as their extension.

## Mi Weigh Data
**Data Source Directory: C:/Data/MW/**

### **Data Format:**
Mi Weigh data have three major events which are being logged (e.g. START, END, SCALE). Each of these events will have its own format as described below:

**START TRANSACTION FORMAT**

`"TIMESTAMP",	"Machine_ID", "FLAG",	"Batch_ID",	"Line",	"Batch_Number",	"Recipe", "Set_Point",	"Tolerance", "Speed",	"e", "T1SP", "Prd_Cost",	"Lbr_Cost",	"Extr_Cost",	"Operator_Qt", "Scale_Qt", "Batch_Qt",	"Line_Leader"`

**END TRANSACTION FORMAT**
`"TIMESTAMP",	"Machine_ID", "FLAG",	"Batch_ID", "Line",	"Recipe", "Total_Packs",	"Total_Wght",	"Total_GA", "Avg_Speed", "KPI", "Avg_Wght",	"AvT1",	"Run_Time",	"Pause_Time",	"Prd_Cost",	"Ga_Cost",	"Lbr_Cost",	"Extr_Cost",	"Total_Cost",	"Pack_Cost", "Line_Leader"`

**SCALE TRANSACTION FORMAT**
`"TIMESTAMP",	"Machine_ID", "FLAG",	"Batch_ID",	"Scale",	"Op_Name",	"Set_Point", "Avg_Wght", "PPM",	"T1PPM"`