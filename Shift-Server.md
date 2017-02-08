The server component gathers available jobs and executes commands from clients. The server is a simple .NET library and needs to run inside a container app, Azure WebJob, or Windows service. 

Two runnable server apps projects are included as quick start templates. 

The Shift.WinService is the standalone Windows service server component, multiple services can be installed in the same server. 

The Shift.WebJob is the Azure WebJob component that can be easily deployed to Azure cloud environment, multiple web jobs can also be deployed to multiple App Services. If you're using Azure, it is highly recommended to locate the Azure SQL and Azure Redis within the same region as the Shift web jobs.

To enable the Shift.Server apps to run jobs shifted from the client apps, the server apps must have:
- All assembly dependencies listed in the assembly list text file. The Shift server will load the DLLs dependencies from this text file during start up. 
An example of the possible content of the assembly list text file:
```
C:\ShiftServer\dependencies\demo.businesslayer.dll
dependencies\demo.datalayer.dll
dependencies\demo.joblogic.*.dll
dependencies\contoso\contoso.timers.dll
..\sosoactive\reports3d.dll
```

- Retrieve application settings, database or Azure connection settings from the config file. All the settings required by the jobs to run successfully must be set in the app.config file or any permanent storage such as Azure Key Vault. Example of some settings in config file:
```
  <connectionStrings>
    <!-- LOCAL SQL -->
    <add name="ShiftDBConnection" connectionString="Data Source=localhost\SQL2014;Initial Catalog=ShiftJobsDB;Integrated Security=SSPI;" providerName="System.Data.SqlClient" />
  </connectionStrings>

  <appSettings>
    <add key="ClientReportFormat" value="PDF" />
    <add key="DefaultLocalization" value="en-US" />

	<!-- Shift Server config -->
    <add key="MaxRunableJobs" value="10" />
    <add key="AssemblyListPath" value="client-assemblies\assemblylist.txt" />
    <add key="ShiftPID" value="-123"/>
    <add key="UseCache" value="true" />
    <add key="CacheConfigurationString" value="localhost:6379"/>
  </appSettings>
```
