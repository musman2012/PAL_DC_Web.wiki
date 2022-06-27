# Data Format - How data would be read from the IoT Gateways 
Each of the data types (Mi Weigh, Production, Engineering) will have its own format and data transfer layer will expect the data to be written in a specific format which will be described below. All the data source files **MUST** have .log as their extension. For this iteration, all the data files will be in the same directory C:/Data/ and data parser will parse the number of attributes to see which type of data it is. If this caused any performance issues, in later stages, a better (but complex) strategy could be used in which separate pipelines are defined for each data types and different source directories could be defined for each data.

## Mi Weigh Data
**Data Source Directory: C:/Data/**

### **Data Format:**
Mi Weigh data have three major events which are being logged (e.g. START, END, SCALE). Each of these events will have its own format as described below:

**START TRANSACTION FORMAT (FLAG = START)**

`"TIMESTAMP",	"Machine_ID", "FLAG",	"Batch_ID", "Line", "Batch_Number", "Recipe", "Set_Point", "Tolerance", "Speed", "e", "T1SP", "Prd_Cost",	"Lbr_Cost", "Extr_Cost", "Operator_Qt", "Scale_Qt", "Batch_Qt",	"Line_Leader", "Tare"`

**END TRANSACTION FORMAT (FLAG = END)**

`"TIMESTAMP",	"Machine_ID", "FLAG",	"Batch_ID", "Line",	"Recipe", "Total_Packs",	"Aggregated_Wght",	"Total_GA", "Avg_Speed", "KPI", "Avg_Wght_End",	"AvT1",	"Run_Time",	"Pause_Time",	"Prd_Cost_End",	"Ga_Cost",	"Lbr_Cost",	"Extr_Cost_End",	"Total_Cost",	"Pack_Cost", "Line_Leader", "Notes"`

**SCALE TRANSACTION FORMAT (FLAG = SCALE)**

`"TIMESTAMP", "Machine_ID", "FLAG", "Batch_ID",	"Scale", "Op_Name", "Set_Point", "Avg_Wght", "Avg_Speed", "PPM", "T1PPM"`

**SCALE AGGREGATED TRANSACTION FORMAT (FLAG = SC_AG)**

`"TIMESTAMP", "Machine_ID", "FLAG", "Batch_ID", "PPM", "Avg_Speed", "Set_Point", "Avg_Wght", "KPI", "GA"`

- In the above transaction, PPM is the sum of PPMs for that minute whereas Avg_Speed is the average.

**Check Weigher TRANSACTION FORMAT (FLAG = CHK_WER)**

This is an optional transaction made after every batch. The data of this transaction is used in the report but it is necessary to notice that this transaction **will not** be ingested for every batch.

`"TIMESTAMP", "Machine_ID", "FLAG", "Batch_ID", "Network_Node", "Program_Number", "Program_Name", "Mode", "Target_Weight", "HiHi_Limit", "Hi_Limit", "Low_Limit", "LoLo_Limit", "Tare_Weight", "Dynamic_Comp", "Limit2", "Limit3", "T1T2", "HiHi_Number", "Over_Number", "Accept_Number", "Under_Number", "LoLo_Number", "PassNumber", "Metal_Number", "Abnormal_Number", "External_Number", "Ex_Metal_Number", "Total_Number", "T1T2_Number", "LoLimit3_Number", "Limit3_2_Number", "Limit2_Hi_Number", "Average_Weight", "Standard_Deviation", "Total_Weight", "Max_Weight", "Min_Weight", "Range", "Total_Weight_All", "Nominal_Weight", "Shift_Weight", "T1", "T2", "Nominal_Speed", "CP", "CPK"`




## Production Data

Production data has three types of records which will be sent to the cloud and following would be the format of them:

**MACHINE PRODUCTION DATA FORMAT (FLAG = PROD)**

`"TIMESTAMP",	"Machine_ID", "FLAG", "User", "Product", "Recipe", "Tool", "Cycles", "Total_Packs_Prod", "Run_Time_Prod", "Idle_Time_Prod", "Alarm_Time",	"Next_Machine",	"Printer"`

**ALARM DATA FORMAT (FLAG = ALARM)**

`"TIMESTAMP",	"Machine_ID", "FLAG", "Alarm_Desc"`

**AUDIT DATA FORMAT (FLAG = AUDIT)**

`"TIMESTAMP",	"Machine_ID", "FLAG", "User Group", "Description", "Value Before", "Value After"`

Number of files for production data will be discussed with Rui. We can have one composite file where all three types of production data is added, or we can have one file for each of the data types. In either case, the data source folder will be the same for Production and Mi Weigh data. As mentioned above, same pipeline will be used and if it caused performance issues, separate pipelines can be used with different source folders.

_It was also discussed that each new insert operation will be made into the new file. Therefore, the ingestion pointer will be kept at the beginning of the file. This will be discussed with Rui further, does it mean we will have a file per minute for Mi Weigh data or we will be accumulating the data of last 10-15 minutes and writing it as one insert operation?_


***

## Engineering Data
**Data Source Directory: C:/Data/**

### **Data Format:**
As a starting point, Engineering data for Seal Station has three major data types: 
1. AlarmServer
2. SealTorque
3. Temp

Initially, we will work on shipping this data to the cloud and will move on to the data format updates and remaining required types in next iterations.

**AlarmServer (FLAG = ENG_ALARM)**

`"TIMESTAMP", "Machine_ID", "FLAG", "Alarm_Text", "Group"`

**SealTorque (FLAG = ENG_TORQUE)**

`"TIMESTAMP", "Machine_ID", "FLAG", "Up_Torque", "Seal_Torque", "Dw_Torque"`

**Temperature (FLAG = ENG_TEMP)**

`"TIMESTAMP", "Machine_ID", "FLAG", "M1", "M2", "M3", "M4", "M5", "M6", "C1", "C2", "C3", "C4"`

***
