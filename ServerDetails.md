## Production Server Details

|Alias|	 Instance|Node1|Node2|IP Address|Port|	 Comments|	 Clustered?|	 VM?|	 Server Basic Spec|Version|
|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----| 
 |SQLAnSQLBnSQLServerAnSQLServerBnVSSQL01nVSSQL02|	 VSDB01|	 MSSQL02|	|	10.10.15.34|	1433|	Main Cluster (SQLA & SQLB)|	Yes|	Yes|	48 vCPUn226 GB RAMnWindows Server 2012 R2|	Microsoft SQL Server 2014 - 12.0.4100.1 (X64) |
 |SQLCn** Decommissioned - Use SQLMS01 or SQLMS02 **|	 VSSQL03|	 SQL05|	 SQL06|	10.10.15.56|	1604|	ASPState CAPSCaching StrongMailDeliveryData|	Yes|	No|	N/A|	Microsoft SQL Server 2014 - 12.0.4100.1 (X64) |
 |SQLE|	 SQL07|	|	|	10.10.15.25|	1604|	DF_Portfolios and Quotes|	No|	Yes|	8 vCPUn16 GB RAMnWindows Server 2012 R2|	Microsoft SQL Server 2014 - 12.0.4100.1 (X64) |
 |DWSQL01nDWSQL02|	 SQLDW01|	|	|	10.10.15.59|	1433|	Consolidated Data Warehouse|	No|	Yes|	16 vCPUn256 GB RAMnWindows Server 2012 R2|	Microsoft SQL Server 2014 - 12.0.4100.1 (X64) |
 |SQLREPL01nDWSQLAnEQSQLREPL01nDWSQLServerA|	 SQLREPL02|	|	|	10.10.15.49|	1433|	|	No|	|	16 vCPUn192 GB RAMnWindows Server 2012R2|	Microsoft SQL Server 2014 - 12.0.4100.1 (X64) |
 |ADVENTSQL01n*Unable to Connect|	 SQLUnexsys01|	|	|	10.10.12.141|	1604|	APX MDM ReportServer|	No|	|	|	2008|
 |BI01|	 BI01|	|	|	10.10.14.27|	1604|	|	No|	Yes|	4 vCPUn12 GB RAMnWindows Server 2008 R2|	Microsoft SQL Server 2012 (SP1) - 11.0.3153.0 (X64)|
 |SQLDIST02|	 SQLDIST02|	|	|	10.10.15.41|	1433|	distributer for all repllication except for on VSDB01|	No|	Yes|	4 vCPUn64 GB RAMnWindows Server 2012R2|	Microsoft SQL Server 2014 - 12.0.4213.0 (X64) |
 |SQLMS01|	 SQLMS01|	|	|	10.10.15.46|	1433|	For Retentions|	No|	Yes|	8 vCPUn64 GB RAMnWindows Server 2012R2|	Microsoft SQL Server 2014 - 12.0.4213.0 (X64) |
 |SQLMS02|	 SQLMS02|	|	|	10.10.15.48|	1433|	For Acquisitions|	No|	Yes|	8 vCPUn64 GB RAMnWindows Server 2012R2|	Microsoft SQL Server 2014 - 12.0.4213.0 (X64) |
 |SQLETL01|	 SQLETL01|	|	|	10.10.12.24|	1433|	|	No|	Yes|	4 vCPUn64 GB RAMnWindows Server 2012R2|	Microsoft SQL Server 2014 - 12.0.4100.1 (X64) |
 |SQLXpressfeed01|	 SQLXpressfeed01|	|	|	10.10.15.42|	1433|	For CAPIQ S&P Expressfeed loader staged data|	No|	Yes|	|	Microsoft SQL Server 2017 (RTM) - 14.0.1000.169 (X64) |

## Staging Server Details

|Alias|	 Instance|Node1|Node2|IP Address|Port|	 Comments|	 Clustered?|	 VM?|	 Server Basic Spec|Version|
|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----| 
|SQLStageAnSQLStageB	|SGSQL01	|	|	|10.10.15.65	|1433	|	|No	|Yes	|8 vCPUn64 GB Ram	"|Microsoft SQL Server 2014 - 12.0.4100.1 (X64)		 |"
|SQLStageE	|SGSQL07	|	|	|10.10.15.76	|1433	|	|No	|Yes	|2 vCPUn16 GB Ram	|Microsoft SQL Server 2014 - 12.0.4100.1 (X64)       |
|SGSQLREPL01n(Decomissioned 10/2017)	|SGSQLREPL01nDWSQLSTAGEA	|	|	|10.10.15.69	|1604	|	|No	|Yes	|2 vCPUn2 GB Ram	|Microsoft SQL Server 2012 (SP1) - 11.0.3153.0 (X64) |
|SGSQLUTL01n*De-activated*	|SGSQLUTL01	|	|	|10.10.15.68	|1433	|	|No	|Yes	|N/A	|Microsoft SQL Server 2012 (SP1) - 11.0.3153.0 (X64) |

## Test Server Details

|Alias|	 Instance|Node1|Node2|IP Address|Port|	 Comments|	 Clustered?|	 VM?|	 Server Basic Spec|Version|
|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----| 
|SQLTEAnSQLTEBnTESSQL02n**Decommissioned 8/29/2017**	|TESQL01	|	|	|10.10.14.54	|1433	|	|No	|Yes	|8 vCPUn32 GB Ram	|Microsoft SQL Server 2014 - 12.0.4100.1 (X64)   |
|SQLTEEn**Decommissioned 8/29/2017**	|TESQL07	|	|	|10.10.14.57	|1433	|	|No	|Yes	|2 cCPUn16 Gb Ram	|Microsoft SQL Server 2014 - 12.0.4100.1 (X64)   |
|TESQLREPL01n(Decomissioned 10/2017)	|TESQLREPL01	|	|	|10.10.14.58	|1604	|	|No	|Yes	|2 vCPUn3 GB Ram	|Microsoft SQL Server 2012 - 11.0.2100.60 (X64)  |
|TEDWSQL01n** Decommissioned**	|TEDWSQL01	|	|	|10..10.14.60	|1604	|	|No	|Yes	|	|Microsoft SQL Server 2012 (SP1) - 11.0.3460.0 ) |
|TESQLDW01	|TESQLDW01	|	|	|10.10.14.51	|1433	|	|No	|Yes	|16 vCPUn96 GB Ram	|Microsoft SQL Server 2014 - 12.0.4100.1 (X64)   |
|TEADVENTSQL01n*Unable to connect	|TEADVENTSQL01	|	|	|10.10.12.139	|	|	|	|	|	|                                                |
|SQLTEDn*Unable to connect	|TESQL04	|	|	|	|	|	|	|	|	|                                                |
|TESQLETL01n(Decomissioned 10/2017)	|TESQLETL01	|	|	|10.10.12.26	|1433	|	|No	|Yes	|4 vCPUn32 GB Ram	|Microsoft SQL Server 2014 - 12.0.4100.1 (X64)   |


## Dev Server Details

|Alias|	 Instance|Node1|Node2|IP Address|Port|	 Comments|	 Clustered?|	 VM?|	 Server Basic Spec|Version|
|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----| 
|SQLDEVA	|DEVSQL01	|	|	|10.10.32.88	|1433	|	|No	|Yes	|2 vCPUn4 GB Ram	 |Microsoft SQL Server 2014 - 12.0.4100.1 (X64) |
|SQLDEVB	|DEVSQL02	|	|	|10.10.32.85	|1604	|	|No	|Yes	|2 vCPUn4 GB Ram	 |Microsoft SQL Server 2012 - 11.0.2100.60 (X64) |
|SQLDEVCn*Unable to connect	|DEVSQL03	|	|	|	|	|	|	|	|	
|SQLDEVE	|DEVSQL04	|	|	|10.10.32.87	|1604	|	|No	|Yes	|2 vCPUn4 GB Ram	 |Microsoft SQL Server 2014 - 12.0.4100.1 (X64) |
|DEVSQLREPL01nDWSQLDEVAn(Decomissioned 10/2017)	|DEVSQLREPL01	|	|	|10.10.32.83	|1604	|	|No	|Yes	|2 vCPUn4 GB Ram	 |Microsoft SQL Server 2012 - 11.0.2100.60 (X64)|
|UNexsys03	|UNexsys03	|	|	|10.10.12.140	|1433	 |For use by new outbound call system only.nStand alone system due to application 'requiring' sys admin access.|	|No	|Yes	|	 |Microsoft SQL Server 2014 - 12.0.2000.8 (X64) |
|DEVSQLMS01	|DEVSQLMS01	|	|	|10.10.15.43	|1433	|	|No	|Yes	|2 VCPUn8 GB Ram	 |Microsoft SQL Server 2014 - 12.0.4213.0 (X64)|
|DEVSQLMS02	|DEVSQLMS02	|	|	|10.10.15.44	|1433	|	|No	|Yes	|2 VCPUn8 GB Ram	 |Microsoft SQL Server 2014 - 12.0.4213.0 (X64) |
