Setting up your project:

1 - On eclipse go to: Window -> Show View -> Data Source Explorer  
2 - Right click Database Connections -> New  
3 - Select Derby  
4 - New Driver Definition (snowflake icon)  
5 - On Name/Type select Derby Embedded JDBC Driver 10.0  
6 - On JAR List find derby.jar located at Java/jdk/db/lib on Windows (If you are on Linux I don't know, sorry)  
7 - Then OK  
8 - Make sure Drivers has now "Derby Embedded JDBC Driver" selected  
9 - Customize properties as you like  
10 - Make sure test connection succeeds  
11 - Next, Next, ..., Finish  
12 - Right Click the recently created Database connection and select "Open SQL Scrapbook"  
13 - Run the sql file in this repository "CreateTable.sql"  