* Avoid Async void 
  Especially because of the way the exceptions are handled when using Async void. When expeception is thrown, it will be raise directly on the SynchronizationContext that was active when the async void method started. In the other hand, with async method with return type Task and Task, exceptions are captured and stored on the Return Task itself, resulting easier and simplier handling. Void returning async methods have a specific purpose: to make asynchronous event handlers possible.

* Async all the way
  Do not mix synchronous and asynchronous code. If you have async method called, make sure all other calls within the such methods are not blocking call. Otherwise you will run into deadlock. 