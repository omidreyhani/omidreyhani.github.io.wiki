### Oversimplified timing test using TimeSpan and DateTime classes in C#.

To time a subroutine we need a variable that is assigned system time as the subroutine is called and we need a variable to store the time as subroutine returns.

Following items affects timing in .Net Environment:

1. The time used by all other processes will be added to this time
2. Garbage collection

How to clear the hurdle of garbage collection using following statements:

1. GC.Collect();
2. GC.WaitForPendingFinalizers();
 
To clear the second hurdle [UserProcessorTime](https://msdn.microsoft.com/en-us/library/system.diagnostics.process.userprocessortime(v=vs.110).aspx) proprety is being employed.

Process.GetCurrentProcess().Threads[0].UserProcessorTime.Subtract(startingTime);

It only give correct result when the program is compiled in the release mode. 

StopWatch is specifically build for timing. 