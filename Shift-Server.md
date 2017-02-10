The server component retrieve available jobs and executes commands from clients. The server is a simple .NET library, not an executable and needs to run inside a container app, such as ASP.NET, WPF, WinForm, Azure WebJob, or Windows service. Multiple server apps can run side by side safely with unique process ID.

The Shift server polls the job queue in regular interval and retrieve ready to run jobs based on first-in, first-out method. The FIFO method can be interrupted based on `run-now` command from clients, the server will attempt to retrieve `run-now` type jobs first and run them before attempting to retrieve other jobs. 

Two runnable server apps projects are included as quick start templates:
- [Shift.WinService](https://github.com/hhalim/Shift.WinService) is the standalone Windows service server component, multiple services can be installed in the same server. 
- [Shift.WebJob](https://github.com/hhalim/Shift.WebJob) is the Azure WebJob component that can be easily deployed to Azure cloud environment, multiple web jobs can also be deployed to multiple App Services. If you're using Azure, it is highly recommended to locate the Azure SQL and Azure Redis within the same region as the web jobs.

To enable the Shift.Server apps to run jobs shifted from the client apps, the server apps must have:
- All assembly dependencies loaded by the Shift server on start.  
There are two dynamic ways to load dependencies. You can set the path location of the assemblies in `AssemblyFolder` configuration or list assembly locations in the assembly list text file set in `AssemblyListPath`. With dynamic loading, any assembly files changes only requires simple Shift server restart.  
You can also reference assembly files directly before server compilation, however any changes may require recompiling your entire server app.  
An example of the possible content of the assembly list text file:
```
C:\ShiftServer\dependencies\demo.businesslayer.dll
dependencies\demo.datalayer.dll
dependencies\demo.joblogic.*.dll
dependencies\contoso\contoso.timers.dll
..\reporting\PDFGenerator.dll
```

- Required application settings, database, cache or Azure settings.  
Use .NET config file, database, or Azure Key Vault to store the required settings. Also the needed settings by running jobs must be retrievable in the app.config file or any reachable permanent storage.  
Example of some settings in config file:
```
  <connectionStrings>
    <!-- LOCAL SQL -->
    <add name="ShiftDBConnection" connectionString="Data Source=localhost\SQL2014;Initial Catalog=ShiftJobsDB;Integrated Security=SSPI;" providerName="System.Data.SqlClient" />
  </connectionStrings>

  <appSettings>
    <!-- Shift Server config -->
    <add key="MaxRunableJobs" value="10" />
    <add key="AssemblyFolder" value="client-assemblies\" />
    <!-- <add key="AssemblyListPath" value="client-assemblies\assemblylist.txt" /> -->
    <add key="ShiftPID" value="Demo123"/>
    <add key="UseCache" value="true" />
    <add key="CacheConfigurationString" value="localhost:6379"/>

    <!-- Client Assemblies Settings -->
    <add key="ClientReportFormat" value="PDF" />
    <add key="DefaultLocalization" value="en-US" />
    <add key="FileTemp" value="C:\myapp\temp" />
  </appSettings>
```

### Configuration
| Configuration | Description |
|--------|-------------|
|DBConnectionString | **Required**. Storage connection string, SQL server is currently supported.|
| ProcessID | **Required**. The name of the Shift server process that's running jobs. |
|UseCache| Default is false. If true then the CacheConfigurationString is required.|
|CacheConfigurationString| The cache configuration, required if UseCache is true. |
| AssemblyFolder | The assemblies folder location required for running jobs. |
|AssemblyListPath| The text file path and name containing the list of assemblies required for jobs. |
| MaxRunnableJobs | Default to 100. The maximum jobs that can run per process. |
| EncryptionKey | Key to encrypt the serialized jobs. Must use the same encryption key as the Shift client that add jobs. |
|ProgressDBInterval | Default to 10 seconds. The main storage interval between progress update from running jobs.|
|ServerTimerInterval | Default to 5 seconds. The polling interval when Shift server checks job queues for runnable jobs. |
|ServerTimerInterval2 | Default to 10 seconds. The polling interval when Shift server runs internal cleanup. |

If `AssemblyListPath` and `AssemblyFolder` are set, only the `AssemblyFolder` setting will be used by Shift Server. Use `AssemblyListPath` to specify specific assembly files to load, `AssemblyFolder` will load all *.DLL in the folder, no recursive path loading is supported at this time.