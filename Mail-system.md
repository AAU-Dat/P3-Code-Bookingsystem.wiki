There are different ways of making an automated mailing system. 
## SQL Server - Database mail
Database Mail is an enterprise solution for sending e-mail messages from the SQL Server Database Engine or Azure SQL Managed Instance. Using Database Mail, your database applications can send e-mail messages to users. The messages can contain query results, and can also include files from any resource on your network.

Database Mail is designed for reliability, scalability, security, and supportability.

The SQL server mailing system uses four primary components
* Configuration and security components
* Messaging components
* Database Mail executable
* Logging and auditing components

Database Mail has two configuration objects: The database configuration objects provide a way for you to configure the settings that Database mail should use when sending an email from your database application or SQL Server Agent.
* Database Mail acounts
* Database Mail profiles

![Database Mail Configuration Object Relationship](https://docs.microsoft.com/en-us/sql/relational-databases/database-mail/media/databasemailprofileaccount.gif?view=sql-server-ver15)

[Further information can be fount at](https://docs.microsoft.com/en-us/sql/relational-databases/database-mail/database-mail?view=sql-server-ver15)