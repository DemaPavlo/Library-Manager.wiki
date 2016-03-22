1. Download and install Microsoft Visual Studio 2015 - https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx;
2. Download and install Microsoft SQL Server and SQL Server Management Studio - https://www.microsoft.com/en-gb/download/details.aspx?id=42299. Choose Express and MgmtStudio from list of downloads;
3. Run SQL Server Management Studio;
4. Go to folder LibraryManager.Database and open files Create.sql, Drop.sql, Insert.sql, Proc.sql;
5. Run (button Execute) files IN ORDER: Create -> Proc -> Insert (Dont run Drop.sql unless you want to delete all database);
6. Go to folder LibraryManager and open file App.config using Visual Studio 2015;
7. In block connectionStrings change the value of connectionString(set name of your Server = YourServerName);
8. Run LibraryManager.sln. Press button Start(Passwords is 'admin' and login is 'admin');