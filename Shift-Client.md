The client component allows client apps to add jobs and send commands to Shift server to stop, delete, reset, and run jobs.

Adding jobs are as easy as using Linq lambda expression.
```
var job = new TestJob();
var jobID = shiftClient.Add(() => job.Start("Hello World"));
```

Complex long running job that report progress can be added easily.
```
var job = new TestJob();
var progress = new SynchronousProgress<ProgressInfo>();
var jobID = shiftClient.Add("Shift.Demo.Client", () => job.Start("Hello World", progress));
```

**Please note** that the progress object added by the Shift client is only a *placeholder* that tells the Shift server to expect a progress event call. The progress object will be *replaced* by a new server side `SynchronousProgress` instance before running the job.

Each job process at any time can have this status:
- No status, ready to run
- Running
- Stopped
- Completed
- Error

A job with error status will also have a detailed error message and stack trace recorded in the database Job table.

#### Configuration
| Configuration | Description |
|--------|-------------|
|DBConnectionString | The storage connection string, SQL server is currently supported.|
|UseCache| If true then the CacheConfigurationString is required, default is false.|
|CacheConfigurationString| The cache configuration, required if UseCache is true |

### Batch Jobs

Shift does not support jobs chaining or batch transaction type jobs. A workaround for this is to use a parent job with multiple sub-jobs and then add and run the parent job in Shift. Please refer to [[Schedule Batch Continuation]] page.
