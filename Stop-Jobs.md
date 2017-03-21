Shift server uses destructive `Thread.Abort()` to stop a long running job. The Shift server does not use System.Threading.Tasks to run jobs, instead it creates a `new Thread()` for each job to enable a hard stop for long running processes. This ensures that running jobs are completely stopped when being asked to.

To prevent `Thread.Abort()` in your job/task, use the `Thread.BeginCriticalRegion` and `Thread.EndCriticalRegion`, as detailed in MSDN [here](https://msdn.microsoft.com/en-us/library/system.threading.thread.begincriticalregion.aspx).

After an exhaustive research on using managed thread and cancellation token, I came to the conclusion that it's not the right one for what I'm trying to accomplish with the Shift server, I may change my opinion when I find a good way to stop long running jobs. 

Long winded explanation follows.

## Why don't you use System.Threading.Tasks managed thread pool?
Because in long running process, there needs to be a way to cancel/stop the process without killing the entire server application and kill other unrelated jobs. Using the CancellationToken does not work very well with out of context, decoupled long running process that Shift is trying to solve. I'm willing to reconsider and use Tasks when I can find a reliable and sure way to completely stop a running job.

**There is no clean way to use CancellationToken without a loop in .NET System.Threading.Tasks**

One way to cancel Task is to throw the `token.ThrowIfCancellationRequested();` after each line, discussed in http://stackoverflow.com/a/24312446/2437862. However this does not fulfill the requirement to cancel operation in the middle of the long running process.
```
using System.Threading.Tasks;
Task.Factory.StartNew(()=> 
{
    // Do long running process 1
    token.ThrowIfCancellationRequested();

    // Do long running process 2
    token.ThrowIfCancellationRequested();
}, token);
```
With the above example, modified from the stackoverflow thread, the only way to stop the running task while in the middle of long running process 1 or 2 is to kill the main application, and will kill all other running tasks. The nature of long running jobs/tasks is that they're taking a substantial amount of time. What's the point of canceling a job or task after the work is finished? So the use of CancellationToken is workable only when you have multiple smaller jobs that can be interrupted by cancellation event, it does not work for long running jobs.

## Cancellation in Managed Threads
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
The `CancelableObject.Cancel()` method must do the clean up of the long running job and also stop the job. How do you stop the long running job in the main `CancelableObject.Start()` method? Probably have to use the object own cancellation tokens, then we're back at square one again for canceling job. 

Implementing `CancelableObject.Cancel()` also makes the long running job much more complex than necessary. It is easier to require the long running process to initialize data cleanly and resets any global variables before it starts. This common requirement is usually already in place for long running processes, since in my experience, experienced developers anticipate possible interruptions and failures in that type of processes and possibility or restarting the same job more than once.

## Thread Stack Size
Since thread is being used for each processes and .NET thread stack size is 1MB by default, please be mindful of how many processes each Shift server can run. Link to Microsoft documentation: [thread stack size](https://msdn.microsoft.com/en-us/library/windows/desktop/ms686774(v=vs.85).aspx).