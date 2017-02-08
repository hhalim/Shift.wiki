###Demos###
Shift.Demo.Client and Shift.Demo.Server provide a good simple console apps that provides a starting point for Shift usage. 

The Shift.Demo.MVC is a much nicer demo which provides a presentation layer for the Shift client and server.

###Infrastructure Setup###

***Database***

Shift requires a Microsoft SQL server database to store all the shifted jobs and progress.
- Create a new database, eg: ShiftDB
- Run the SQL script to create the Shift database tables.
The SQL script is located in https://github.com/hhalim/Shift/blob/master/Shift/Database/create_db.sql

***Cache***

The use of a cache is optional, however jobs that takes advantage of using Shift progress event without a cache may overwhelm the database connection without a cache mechanism. 

Without cache the progress event caller is set to store progress data only every 10 seconds into the SQL table, use `ServerConfig.ProgressDBInterval` setting to adjust this interval.

Redis cache or Azure Cache is supported by default. You can use your custom caching solution and register using Autofac in the Shift project. See Shift.DataLayer.Redis as your custom caching template.

Set up a Redis cache, and record the cache connection string.

###Shift Client###


###Shift Server###

