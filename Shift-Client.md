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

The `TestJob.Start()` method contains the progress code. The Shift server progress event handler will capture the progress event from `TestJob` while the job is running.
```
public class TestJob
{
	public void Start(string value, IProgress<ProgressInfo> progress)
	{
		var total = 10;

		var note = "";
		for (var i = 0; i < total; i++)
		{
			note += i + " - " + value + "<br/> \n";

			var pInfo = new ProgressInfo();
			pInfo.Percent = (int)Math.Round(((i + 1) / (double)total) * 100.00, MidpointRounding.AwayFromZero); ;
			pInfo.Note = note;
			if (progress != null)
				progress.Report(pInfo);

			Thread.Sleep(2500);
		}

		return;
	}
}
```
Each job process at any time can have this status:
- No status, ready to run
- Running
- Stopped
- Completed
- Error

A job with error status will also have a detailed error message and stack trace recorded in the database Job table.

### Batch Jobs

Shift does not support jobs chaining or batch transaction type jobs. A workaround for this is to use a parent job with multiple sub-jobs and then add and run the parent job in Shift. Please refer to [[Schedule Batch Continuation]] page.
