
***
**Production**

|Alias|	 Instance|Node1|Node2|IP Address|Port|	 Comments|	 Clustered?|	 VM?|	 Server Basic Spec|Version|
|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----| 
 |**SQLAnSQLBnSQLServerAnSQLServerBnVSSQL01nVSSQL02**|	 *VSDB01*|	`MSSQL02`|	|	10.10.15.34|	1433|	Main Cluster (SQLA & SQLB)|	Yes|	Yes|	48 vCPUn226 GB RAMnWindows Server 2012 R2|	Microsoft SQL Server 2014 - 12.0.4100.1 (X64) nnEnterprise Edition Core-based Licensing (64-bit) on Windows NT 6.3 <X64> (Build 9600 )|
 |SQLCn** Decommissioned - Use SQLMS01 or SQLMS02 **|	 VSSQL03|	 SQL05|	 SQL06|	10.10.15.56|	1604|	ASPState CAPSCaching StrongMailDeliveryData|	Yes|	No|	N/A|	Microsoft SQL Server 2014 - 12.0.4100.1 (X64) nnEnterprise Edition Core-based Licensing (64-bit) on Windows NT 6.3 <X64> (Build 9600 )|
 |SQLE|	 SQL07|	|	|	10.10.15.25|	1604|	DF_Portfolios and Quotes|	No|	Yes|	8 vCPUn16 GB RAMnWindows Server 2012 R2|	Microsoft SQL Server 2014 - 12.0.4100.1 (X64) nnEnterprise Edition (64-bit) on Windows NT 6.3 <X64> (Build 9600 ) (Hypervisor)|
 |DWSQL01nDWSQL02|	 SQLDW01|	|	|	10.10.15.59|	1433|	Consolidated Data Warehouse|	No|	Yes|	16 vCPUn256 GB RAMnWindows Server 2012 R2|	Microsoft SQL Server 2014 - 12.0.4100.1 (X64) nnEnterprise Edition Core-based Licensing (64-bit) on Windows NT 6.3 <X64> (Build 9600 ) (Hypervisor)|
 |SQLREPL01nDWSQLAnEQSQLREPL01nDWSQLServerA|	 SQLREPL02|	|	|	10.10.15.49|	1433|	|	No|	|	16 vCPUn192 GB RAMnWindows Server 2012R2|	Microsoft SQL Server 2014 - 12.0.4100.1 (X64) nnEnterprise Edition Core-based Licensing (64-bit) on Windows NT 6.3 <X64> (Build 9600 ) (Hypervisor)|
 |ADVENTSQL01n*Unable to Connect|	 SQLUnexsys01|	|	|	10.10.12.141|	1604|	APX MDM ReportServer|	No|	|	|	2008|
 |BI01|	 BI01|	|	|	10.10.14.27|	1604|	|	No|	Yes|	4 vCPUn12 GB RAMnWindows Server 2008 R2|	Microsoft SQL Server 2012 (SP1) - 11.0.3153.0 (X64) ntnEnterprise Edition (64-bit) on Windows NT 6.1 <X64> (Build 7601 Service Pack 1) (Hypervisor)|
 |SQLDIST02|	 SQLDIST02|	|	|	10.10.15.41|	1433|	distributer for all repllication except for on VSDB01|	No|	Yes|	4 vCPUn64 GB RAMnWindows Server 2012R2|	Microsoft SQL Server 2014 - 12.0.4213.0 (X64) ntnEnterprise Edition Core-based Licensing (64-bit) on Windows NT 6.3 <X64> (Build 9600 ) (Hypervisor)|
 |SQLMS01|	 SQLMS01|	|	|	10.10.15.46|	1433|	For Retentions|	No|	Yes|	8 vCPUn64 GB RAMnWindows Server 2012R2|	Microsoft SQL Server 2014 - 12.0.4213.0 (X64) nnEnterprise Edition Core-based Licensing (64-bit) on Windows NT 6.3 <X64> (Build 9600 ) (Hypervisor)|
 |SQLMS02|	 SQLMS02|	|	|	10.10.15.48|	1433|	For Acquisitions|	No|	Yes|	8 vCPUn64 GB RAMnWindows Server 2012R2|	Microsoft SQL Server 2014 - 12.0.4213.0 (X64) nnEnterprise Edition Core-based Licensing (64-bit) on Windows NT 6.3 <X64> (Build 9600 ) (Hypervisor)|
 |SQLETL01|	 SQLETL01|	|	|	10.10.12.24|	1433|	|	No|	Yes|	4 vCPUn64 GB RAMnWindows Server 2012R2|	Microsoft SQL Server 2014 - 12.0.4100.1 (X64) nnEnterprise Edition (64-bit) on Windows NT 6.3 <X64> (Build 9600 ) (Hypervisor)|
 |SQLXpressfeed01|	 SQLXpressfeed01|	|	|	10.10.15.42|	1433|	For CAPIQ S&P Expressfeed loader staged data|	No|	Yes|	|	Microsoft SQL Server 2017 (RTM) - 14.0.1000.169 (X64) Aug 22 2017 17449 Copyright (C) 2017 Microsoft Corporation Enterprise Edition Core-based Licensing (64-bit) on ) (Hypervisor)|

***

***

***

***

***
