Stopping a long running job deserves it's own page, since this is a rather complex and confusing part.

The bottom line is that the Shift server uses destructive Thread.Abort() to stop a long running job. The Shift server does not use System.Threading.Tasks to run jobs, instead it creates a `new Thread()` for each job to enable a hard stop for long running processes. 

After an exhaustive research on using managed thread and cancellation token, I came to the conclusion that it's not the right one for what I'm trying to accomplish with the Shift server, I may change my opinion when I find a good way to stop long running jobs. 

Long winded explanation follows.

### Why am I not using System.Threading.Tasks managed thread pool?
Because in long running process, there needs to be a way to cancel/stop the process without killing the entire application thread, and using the CancellationToken does not work very well with out of context, de-coupled long running process that Shift trying to solve.

**There is no clean way to use CancellationToken without a loop in .NET**

One way is to throw the `token.ThrowIfCancellationRequested();` after each line, discussed in http://stackoverflow.com/a/24312446/2437862. However this does not fulfill the requirement to cancel operation in the middle of the long running process.

### Cancellation in Managed Threads
Here is an MSDN article about cancellation in managed thread: https://msdn.microsoft.com/en-us/library/dd997364%28v=vs.110%29.aspx?f=255&MSPPError=-2147217396

The object cancellation discussed in the MSDN article section *Operation Cancellation Versus Object Cancellation* was also considered for the Shift server job cancellation. However this method of cancellation requires that the each jobs implement a method that cancel itself. 
```
class CancelableObject
{
	public string id;

	public CancelableObject(string id)
	{
		this.id = id;
	}

	public void Cancel() 
	{ 
		Console.WriteLine("Object {0} Cancel callback", id);
		// Perform object cancellation here.
	}

	public void Start() 
	{
		// Long running process here
	}
}
```
The `CancelableObject.Cancel()` method must do the clean up of the long running job and also stop the job. How do you stop the long running job in the main `CancelableObject.Start()` method? Probably have to use the object own cancellation tokens or `SqlCommand.Cancel()`, then we're back at square one again for canceling task. 

However, this makes the long running job much more complex than necessary. It is far easier to require the long running process to initialize data cleanly and resets any global variables before it starts. This common requirement is usually already in place for long running process, since in my experience, experienced developers anticipate possible interruptions and failures in that type of processes.