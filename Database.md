These are the considerations during the various stages of database setup

# Database project
Using a visual studio SQL server database project allows the group to share a common schema and setup of the database, and to have a variant of the database running on their local machine. It also gives increased control over the testing, as the existence of a post deployment script allows for easy setup of the same test multiple times in a row.

# Tables
Should there be a Guest and a Reservation table in the database? Should we have 3 tables maybe? Reservation Information, Guest Information and a combined table of these? Or a Reservation State table? How should archiving/deleting be handled in any case?

## Reservation
For dates in sql, there exists a [SqlDataReader.GetDatetime](https://docs.microsoft.com/en-us/dotnet/api/system.data.sqlclient.sqldatareader.getdatetime?redirectedfrom=MSDN&view=dotnet-plat-ext-6.0#System_Data_SqlClient_SqlDataReader_GetDateTime_System_Int32_) method

While describing the database table based on the report models, it occured to me: should 'approved', 'deposit paid', 'rent paid', 'deposit refunded' and 'cancelled' be represented with dates instead of boolean values (bits in SQL)? In this case, they should allow null.

## Guest
The primary reason to have users in a separate table is for future extension with user login information. Even then, further extension of the database may be required.

Should there be a 'type' in the database model, to handle the fact that users are generally abstract, and there are different types.

### Administrators
Should the members of the association be represented strongly in the database, and perhaps keep track of the 'transactions' they perform on reservations?

# Stored Procedures
So far as is possible, keep the Sql queries as parameterized, stored procedures. This will keep complexity low and extension easy.