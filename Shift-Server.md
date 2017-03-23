The server component retrieves available jobs and executes commands from clients. The server is a simple .NET library, not an executable and needs to run inside a container app, such as ASP.NET, WPF, WinForm, Azure WebJob, or Windows service. Multiple server apps can run side by side safely with unique process ID.

The Shift server polls the job queue in regular interval and retrieves ready to run jobs based on first-in, first-out method. The FIFO method can be interrupted based on `run-now` command from clients, the server will attempt to retrieve `run-now` jobs first and without regards to the FIFO creation order. 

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
    <!--
    <add name="ShiftDBConnection" connectionString="Data Source=localhost\SQL2014;Initial Catalog=ShiftJobsDB;Integrated Security=SSPI;" providerName="System.Data.SqlClient" />
    -->
    <add name="ShiftDBConnection" connectionString="localhost:6379" providerName="System.Data.Redis" />
  </connectionStrings>

  <appSettings>
    <!-- Shift Server config -->
    <add key="MaxRunableJobs" value="10" />
    <add key="AssemblyFolder" value="client-assemblies\" />
    <!-- <add key="AssemblyListPath" value="client-assemblies\assemblylist.txt" /> -->
    <add key="ShiftPID" value="Demo123"/>

    <!-- 
    <add key="ThreadMode" value="thread"/>
    -->
    <add key="ThreadMode" value="task" />

    <!-- 
    <add key="StorageMode" value="mssql" />
    -->
    <add key="StorageMode" value="redis" />

    <!-- Set to 0 or low 1 sec for StorageMode = redis-->
    <add key="ProgressDBInterval" value="00:00:00" />

    <!-- Shift AutoDelete -->
    <add key="AutoDeletePeriod" value="120" />

    <!--
    <add key="UseCache" value="true" />
    <add key="CacheConfigurationString" value="localhost:6379"/>
    -->
  </appSettings>
```

### Configuration
| Configuration | Description |
|--------|-------------|
|StorageMode| **Required**. Either a Redis server: 'redis' or Microsoft SQL server: 'mssql' |
|DBConnectionString | **Required**. Storage connection string, Redis or SQL server is currently supported.|
| ProcessID | **Required**. The name of the Shift server process that's running jobs. |
|UseCache| Default is false. If true then the CacheConfigurationString is required.|
|CacheConfigurationString| The cache configuration, required if UseCache is true. |
| AssemblyFolder | The assemblies folder location required for running jobs. |
|AssemblyListPath| The text file path and name containing the list of assemblies required for jobs. |
| MaxRunnableJobs | Default to 100. The maximum jobs that can run per Shift server. |
| EncryptionKey | Key to encrypt the serialized jobs. Must use the same encryption key as the Shift client that add jobs. |
|ProgressDBInterval | Default to 10 seconds. The main storage interval between progress update from running jobs.|
|ServerTimerInterval | Default to 5 seconds. The polling interval when Shift server checks job queues for runnable jobs. |
|ServerTimerInterval2 | Default to 10 seconds. The polling interval when Shift server runs internal cleanup. |
|AutoDeletePeriod| Default is 168 hours (7 days). Auto delete jobs 7 days or older. Set to null to turn off auto deletion.|
|AutoDeleteStatus| Default to Completed. Auto delete only jobs with status defined in config. Set to null to ignore status. |
|ThreadMode| Default to "task". Run jobs using the [System.Threading.Tasks](https://msdn.microsoft.com/en-us/library/system.threading.tasks(v=vs.110).aspx) or [System.Threading.Thread](https://msdn.microsoft.com/en-us/library/system.threading.thread(v=vs.110).aspx) |

If `AssemblyListPath` and `AssemblyFolder` are set, only the `AssemblyFolder` setting will be used by Shift Server. Use `AssemblyListPath` to specify specific assembly files to load, `AssemblyFolder` will load all *.DLL in the folder, no recursive path loading is supported at this time. The `AssemblyFolder` and `AssemblyListPath` can be set to empty for server app with direct references to the required job assemblies. Please refer to [Assembly Loading](https://github.com/hhalim/Shift/wiki/Assembly-Loading) for more info.

The Shift server regularly deletes older jobs, which is by default any jobs older than 7 days. To turn off the auto deletion, set the `AutoDeletePeriod` to null, by default only completed jobs are deleted. To auto delete older jobs with no regard to their status, set the `AutoDeleteStatus` to null. To delete jobs with other statuses, set `AutoDeleteStatus` with multiple `JobStatus`, null is also a valid status, it means the job is ready to run. 
```
config.AutoDeleteStatus = new List<JobStatus?> { JobStatus.Stopped, JobStatus.Completed }; //Auto delete only jobs that had Stopped or Completed 
```