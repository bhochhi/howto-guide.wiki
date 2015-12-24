When you have maven project and maven build system in your machine, it is important to understanding how the system works:

1. How project knows how to get dependencies?
2. How project manage the dependencies?
3. Where those dependencies are stored?
4. What does it means for the project when maven settings has different kinds of repositories and update policies?
5. Where is this settings file located?
6. What are the minimal configuration needed for maven to work? 
7. etc...

This all started when I got confused about how the whole system is working when your settings.xml has repository with update policy defined as "always" and how it effects the application using such dependencies. So, I wanted to get deep into this.


Basics
_
After you install the maven 3, you need to make sure you have two environment variable defined: M2_HOME(pointing to maven installation directory) and JAVA_HOME(pointing to JDK installation directory). 


 



https://maven.apache.org/settings.html
