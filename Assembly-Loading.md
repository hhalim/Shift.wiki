###Assembly List

It is important to understand how the Shift server loads the client assemblies to avoid file not found or file access errors. 

Best practice is to use a sub folder under the server executable and to use relative path for path locations. If you're using assembly list text file, mix use of absolute or relative path is allowed in the same file.

For relative path, the base directory is always the server app domain starting executable location, which is returned by the .NET `AppDomain.CurrentDomain.BaseDirectory`. This is different than the `System.Environment.CurrentDirectory`, which will return C:\Windows\system32 for Windows services, not the location of the running service.

For example:
Executable job server is in C:\Shift\Shift.Demo.Server.exe.
Client DLLs are in sub folder C:\Shift\client-assemblies\.
The base directory is always starting at: C:\Shift\

Various possible path usage in assembly list text file with the above example:

| In File | Server Conversion |
|---------|-------------------|
| client-assemblies\Shift.Demo.Jobs.dll | C:\Shift\client-assemblies\Shift.Demo.Jobs.dll |
| Shift.Demo.Jobs.dll | C:\Shift\Shift.Demo.Jobs.dll |
| C:\Shift\client-assemblies\Shift.Demo.Jobs.dll | C:\Shift\client-assemblies\Shift.Demo.Jobs.dll |
| \client-assemblies\Shift.Demo.Jobs.dll | C:\client-assemblies\Shift.Demo.Jobs.dll |
| ..\Shift.Demo.Jobs.dll | C:\Shift.Demo.Jobs.dll |
