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

Further information can be found [here](https://docs.microsoft.com/en-us/sql/relational-databases/database-mail/database-mail?view=sql-server-ver15)

## SMTP (Unsure if this is available for NET 5.0 or just obsolete)
Simple Mail Transfer Protocol is allegedly the most common communication standard used in email transmission, because it is quick and easy. 

This is a library/namespace `System.Net.Mail`, specifically made for ASP.NET to automate communication. 

It uses the `SmtpClicent` class as an application to mail using the SMTP. `MailMessage` is the mail class that is used to construct a mail, it includes the following properties `Attachment, Bcc, CC, BodyEncodining, HeadersEncoding, Body, Priority, To, ReplyToList, From, Subject`

Further information can be found [here](https://docs.microsoft.com/en-us/dotnet/api/system.net.mail?view=net-5.0) and [here](https://mailtrap.io/blog/send-emails-in-net/)

## SendGrid - Email API
If you have a lacking understanding of STMP after reading the previous section and provided sources, then please read [this](https://docs.sendgrid.com/for-developers/sending-email/getting-started-smtp)

First of all, it must be stated that this is freely available with some non essential missing features.[1](https://sendgrid.com/marketing/sendgrid-services-cro/)



