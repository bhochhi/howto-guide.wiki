* __Avoid Async void__

  Especially because of the way the exceptions are handled when using Async void. When expeception is thrown, it will be raise directly on the SynchronizationContext that was active when the async void method started. In the other hand, with async method with return type Task and Task, exceptions are captured and stored on the Return Task itself, resulting easier and simplier handling. Void returning async methods have a specific purpose: to make asynchronous event handlers possible.

* __Async all the way__

  Do not mix synchronous and asynchronous code. If you have async method called, make sure all other calls within the such methods are not blocking call. Otherwise you will run into deadlock. Check out the following example from [msdn](https://msdn.microsoft.com/en-us/magazine/jj991977.aspx)

```c#
public static class DeadlockDemo
{
  private static async Task DelayAsync()
  {
    await Task.Delay(1000);
  }
  // This method causes a deadlock when called in a GUI or ASP.NET context.
  public static void Test()
  {
    // Start the delay.
    var delayTask = DelayAsync();
    // Wait for the delay to complete.
    delayTask.Wait();
  }
}
```
The code has no issue on console application however, if you call Test method in a GUI or ASP.NET context, it will suffer from deadlock. This is because of the way await handles contexts. By default, when an incomplete Task is awaited, the current "context" is captured and used to resume the method when the Task completes. This "context" is the current SynchronizationContext unless it's null, in which case it's the current TaskScheduler. GUI and ASP.NET applicatin have a SynchronizationContext that permits only one chunk of code to run at a time. When the await completes, it attampts to execute the remainder of the async method within the captured context. But that context already has a thread in it, which is synchronously waiting for the async method to complete.


