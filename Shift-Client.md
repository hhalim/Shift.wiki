The client component allows client apps to add jobs and send commands to Shift server to stop, delete, reset, and run jobs.

Adding jobs are as easy as using Linq lambda expression.
```
var job = new TestJob();
var jobID = jobClient.Add(() => job.Start("Hello World!"));
```

Complex long running job that report progress can be added easily.
```
var job = new TestJob();
var progress = new SynchronousProgress<ProgressInfo>();
var token = (new CancellationTokenSource()).Token; 
var jobID = jobClient.Add("Shift.Demo.Client", () => job.Start("Hello World", progress, token));
```
**Please note** that the progress object added by the Shift client is only a *placeholder* that tells the Shift server to expect a progress event call. The progress object will be *replaced* by a new server side `SynchronousProgress` instance before running the job.

To update an existing job, use the `Update` method. Only non-running jobs are updateable. Updating a job also resets all updated job properties, dates, progress, and status.
```
var count = jobClient.Update(jobID, () => job.Start("Update Hello World!"));
```

Each job process at any time can have this status:
- No status, ready to run
- Running
- Stopped
- Completed
- Error

A job with error status will also have a detailed error message and stack trace recorded in the database queue table.

## Restrictions
Several restrictions must be observed when adding jobs to the queue:
* Only public methods can be started by Shift server.
* Unassigned generic type parameters are not supported.
* No global methods, only class methods.
* No Async methods (Task) for jobs invocation.
* Out and Ref parameters are not supported.

Those restrictions are in place mainly because Shift server may run in a completely separate process from client app.

## Configuration
| Configuration | Description |
|--------|-------------|
|DBConnectionString | The storage connection string, SQL server is currently supported.|
|UseCache| If true then the CacheConfigurationString is required, default is false.|
|CacheConfigurationString| The cache configuration, required if UseCache is true |

## Action and Commands
Shift client has several actions and commands. Action have immediate impact to jobs, however command must wait for the Shift server running the jobs to execute the command.

| Action | Method | Description |
|--------|--------|-------------|
| Reset | ResetJobs(IList<int> jobIDs) | Reset job status and progress. |
| Delete | DeleteJobs(IList<int> jobIDs) | Delete jobs in queue. |

| Command | Method | Description |
|---------|--------|-------------|
| Run Now | SetCommandRunNow(IList<int> jobIDs) | Highest priority to non-running jobs. |
| Stop | SetCommandStop(IList<int> jobIDs) | Stop running or non-running jobs. |
| Stop and Delete | SetCommandStopDelete(IList<int> jobIDs)| Stop and delete running or non-running jobs. |

There are also several methods to get job information and progress.

| Method | Description |
|--------|-------------|
| GetJob(int jobID) | Return specific job instance based on jobID. |
| GetJobView(int jobID) | Return jobView instance based on jobID. |
| GetJobStatusCount(string appID, string userID) | Return total count of all job statuses (running, not running, completed, stopped, with errors). Both appID and userID are optional.|
| GetProgress(int jobID) | Return the current progress of a job from cache and DB. |
| GetCachedProgress(int jobID) | Return the current progress of a job from cache only. |

The `appID` is required to identify jobs for multi-tenant application. The `userID` field is optional to allow status count by user's submitted jobs. Please, note that the Shift server does not run jobs by specific app or user, the Shift server use FIFO and polling to pick up jobs from the queue.

### Batch Jobs
Shift does not have a built-in jobs chaining or batch transaction process. A workaround for this is to use a single wrapper job with multiple child jobs and then run the wrapper job in Shift. Please refer to [[Schedule Batch Continuation]] page.
