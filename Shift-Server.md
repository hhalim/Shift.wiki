The server component retrieve available jobs and executes commands from clients. The Shift server is a simple .NET library and needs to run inside a container app, Azure WebJob, or Windows service. 

The Shift server polls the job queue in regular interval and retrieve ready to run jobs based on first-in, first-out method. The FIFO method can be interrupted based on `run-now` command from clients, the server will attempt to retrieve `run-now` type jobs first and run them before attempting to retrieve other jobs. 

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

- Use application settings, database or Azure connection settings. Use .NET config file, database, or Azure Key Vault to store those required settings. All the settings required by jobs must be set retrievable in the app.config file or any reachable permanent storage. 
Example of some settings in config file:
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

#### Configuration
| Configuration | Description |
|--------|-------------|
|DBConnectionString | Required. Storage connection string, SQL server is currently supported.|
|UseCache| Default is false. If true then the CacheConfigurationString is required.|
|CacheConfigurationString| The cache configuration, required if UseCache is true. |
| AssemblyFolder | The assemblies folder location required for running jobs. |
|AssemblyListPath| The text file path and name containing the list of assemblies required for jobs. |
| ProcessID | The name of the Shift server process that's running jobs. |
| MaxRunnableJobs | Default to 100. The maximum jobs that can run per process. |
| EncryptionKey | Key to encrypt the serialized jobs. Must use the same encryption key as the Shift client that add jobs. |
|ProgressDBInterval | Default to 10 seconds. The main storage interval between progress update from running jobs.|
|ServerTimerInterval | Default to 5 seconds. The polling interval when Shift server checks job queues for runnable jobs. |
|ServerTimerInterval2 | Default to 10 seconds. The polling interval when Shift server runs internal cleanup. |

If `AssemblyListPath` and `AssemblyFolder` are set, only `AssemblyFolder` will be used by Shift Server. Use `AssemblyListPath` to specify specific assembly files to load, `AssemblyFolder` will load all *.DLL in the folder.