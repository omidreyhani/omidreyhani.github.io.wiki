### Oversimplified timing test using TimeSpan and DateTime classes in C#.

To time a subroutine we need a variable that is assigned system time as the subroutine is called and we need a variable to store the time as subroutine returns.

Following items affects timing in .Net Environment:

1. The time used by all other processes will be added to this time
2. Garbage collection


GC.Collect();
GC.WaitForPendingFinalizers();
 


