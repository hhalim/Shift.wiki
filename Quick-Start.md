Jobs that can be shifted and run by Shift server have to have these characteristics:
- Must be a self contained jobs. It generally can't depend on any specific server resources. With multiple Shift servers running, there is no guarantee that certain job is running under certain server.
- All configuration and information needed by the jobs are either passed through the serialized parameters or reachable in a global storage that the Shift servers can connect to.
- No support for out or ref type parameters, such as `MyMethod(ref myValue)` or `MyMethod(out myValue)`. The background jobs will be running in a completely different process and thread than the initial app that pushes the jobs to the queue.

## Infrastructure Setup

**.NET Framework**

Requires .NET Framework 4.6.1

**Storage**

Shift requires a database to store all the jobs and progress data. Shift depends on Redis or Microsoft SQL Server 2008 and later. 

To install Redis for windows, go to [Redis github](https://github.com/MSOpenTech/redis) project site and I recommend using their latest release [Redis-x64-<version>.msi](https://github.com/MSOpenTech/redis/releases) package to install Redis. A helpful client for Redis is the [Redis Desktop Manager](https://redisdesktop.com/).

To install MongoDB, go to [MongoDB](https://www.mongodb.com/) and download the [Community Server](https://www.mongodb.com/download-center) edition. Use the documentation to [Install MongoDB Community Edition on Windows] (https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/).

To use SQL Server, please run the SQL script to create the Shift database and tables. The SQL script is in [create_db.sql](https://github.com/hhalim/Shift/blob/master/Shift/Database/create_db.sql).

**Cache**

The use of cache is optional only for Microsoft SQL database, other storage options do not use the cache feature. The cache feature allows the Shift's progress event to not overwhelm the SQL database connection. The progress event can be very chatty, depending on how often the event is triggered by your jobs. 

Without cache the progress event handler is by default configured to store progress data every 10 seconds, use `ServerConfig.ProgressDBInterval` server setting to adjust this interval. For Redis or MongoDB storage without cache, set the `ServerConfig.ProgressDBInterval` to "00:00:00" or low value, such as "00:00:01" second. 

Redis cache or Azure Cache is supported by default. You can also use other custom caching solution and register using Autofac dependency injection in the Shift project. Use `Shift.Cache.Redis` project as your custom caching template.

## Shift Client
Use [nuget.org](https://www.nuget.org/packages/Shift) to install Shift then build your application. It is best to have a single static Shift client per client app. The Shift client requires the `DBConnectionString` for storage connection.

Redis configuration example:
```
class Program
{
	private static JobClient jobClient; //the Shift job client
	static void Main(string[] args)
	{
		InitShiftClient();
		//More code ...
	}

	private static void InitShiftClient()
	{
		var config = new Shift.ClientConfig();
		config.DBConnectionString = "localhost:6379";
		config.StorageMode = "redis"; 
		jobClient = new JobClient(config);
	}
}
```


SQL server usage and cache example:
```
class Program
{
	private static JobClient jobClient; //the Shift job client
	static void Main(string[] args)
	{
		InitShiftClient();
		//More code ...
	}

	private static void InitShiftClient()
	{
		var config = new Shift.ClientConfig();
		config.StorageMode = "mssql"; 
		config.DBConnectionString = "Data Source=localhost\SQL2014;Initial Catalog=ShiftJobsDB;Integrated Security=SSPI;";
		config.UseCache = true;
		config.CacheConfigurationString = "localhost:6379"; 
		//config.EncryptionKey = "[OPTIONAL_ENCRYPTIONKEY]"; //optional, will encrypt parameters in DB
		jobClient = new JobClient(config);
	}
}
```

Once the Shift client is initialized, it's time to add jobs to the Shift queue.
```
private static void AddJob()
{
	var job = new TestJob();
	var progress = new SynchronousProgress<ProgressInfo>();
	var token = (new CancellationTokenSource()).Token; 
	var jobID = jobClient.Add("Shift.Demo.Client", () => job.Start("Hello World", progress, token));
}

public class TestJob
{
	public void Start(string value, IProgress<ProgressInfo> progress, CancellationToken token)
	{
		var total = 10;

		var note = "";
		for (var i = 0; i < total; i++)
		{
			if (token.IsCancellationRequested)
			{
				token.ThrowIfCancellationRequested(); //throw OperationCanceledException
			}
			
			note += i + " - " + value + "<br/> \n";

			var pInfo = new ProgressInfo();
			pInfo.Percent = (int)Math.Round(((i + 1) / (double)total) * 100.00, MidpointRounding.AwayFromZero); ;
			pInfo.Note = note;
			if (progress != null)
				progress.Report(pInfo);

			Thread.Sleep(2500); //do work here
		}

		return;
	}
}
```

As a reference, check out the console app [Shift.Demo.Client](https://github.com/hhalim/Shift.Demo.Client) that demonstrates a simple use of Shift client.

## Shift Server
Use [nuget.org](https://www.nuget.org/packages/Shift) to install Shift and all dependencies. Another option is to manually build Shift project and reference `Shift.dll` in your server container. The server container can be any type of windows .NET app. Example Shift servers containers using [Windows service](https://github.com/hhalim/Shift.WinService) or [Shift Azure WebJob](https://github.com/hhalim/Shift.WebJob) are already provided.

Using the Redis storage option:
```
class Program
{
	private static JobServer jobServer;

	static void Main(string[] args)
	{
		InitShiftServer();

		//Additional code here....

		jobServer.StopServer(); //always stop server before terminating app
	}
	
	private static void InitShiftServer()
	{
		var config = new Shift.ServerConfig();
		config.AssemblyFolder = "client-assemblies\";
		config.MaxRunnableJobs = 100;
		config.ProcessID = "ShiftDemo123"; //demo/testing ID
		config.StorageMode = "redis"; 
		config.DBConnectionString = "localhost:6379";
		config.ProgressDBInterval = TimeSpan.Parse("00:00:00");

		jobServer = new JobServer(config);
	}
}
```

Using the SQL storage mode:
```
class Program
{
	private static JobServer jobServer;

	static void Main(string[] args)
	{
		InitShiftServer();

		//Additional code here....

		jobServer.StopServer(); //always stop server before terminating app
	}
	
	private static void InitShiftServer()
	{
		var config = new Shift.ServerConfig();
		config.AssemblyFolder = "client-assemblies\";
		config.MaxRunnableJobs = 100;
		config.ProcessID = "ShiftDemo123"; //demo/testing ID
		config.StorageMode = "mssql"; 
		config.DBConnectionString = "Data Source=localhost\SQL2014;Initial Catalog=ShiftJobsDB;Integrated Security=SSPI;";
		config.UseCache = true;
		config.CacheConfigurationString = "localhost:6379";

		jobServer = new JobServer(config);
	}
}
```

As a reference, use the demo console app [Shift.Demo.Server](https://github.com/hhalim/Shift.Demo.Server). Run both the demo client and server to see Shift in action.

For other configuration options and detailed explanations, to go [[Shift Client]] and [[Shift Server]] pages.
