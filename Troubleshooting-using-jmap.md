[jmap](https://docs.oracle.com/javase/8/docs/technotes/tools/unix/jmap.html) is a utility tool that prints heap memory details of a java process. I found this very useful when I was having __java.lang.OutOfMemoryError: PermGen space exceptions__. I use this tool to monitor the PermGen memory over the time so that I could assign appropriate PermGen and that resolved my problem. When you get PermGen memory exception, its not memory leak, you just need to adjust PermGen memory size. Also One thing I found, if you are setting memory size through the command line, make sure you -XX: parameters at the beginning after java command else, I found the setting doesn't take effects and I discovered this using jmap command.

__command to print process heap memory details:__ 
```
jmap -heap pid
```
 
__java app execution__
```
 java -XX:MaxPermSize=256MB <any other JVM parameters> -jar filename.jar
```