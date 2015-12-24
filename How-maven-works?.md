When you have maven project and maven build system in your machine, it is important to understanding how the whole system works. Maven is built with principle of convention over configuration. So, knowing how maven works means knowing:

0. What is the Workflow of maven project?
1. How project knows how to get dependencies?
2. How project manage the dependencies?
3. Where those dependencies are stored?
4. What does it means for the project when maven settings has different kinds of repositories and update policies?
5. Where is this settings file located?
6. What are the minimal configuration needed for maven to work? 
7. etc...

This all started when I got confused about how the whole system is working when your settings.xml has repository with update policy defined as "always" and how it effects the application using such dependencies. So, I wanted to get deep into this.


Basics
-
After you install the maven 3, you need to make sure you have two environment variable defined: M2_HOME(pointing to maven installation directory) and JAVA_HOME(pointing to JDK installation directory). Also add Maven bin folder($M2_HOME/bin) in your PATH. 

Now you can have maven project working in your machine. Any maven project will have `pom.xml` in its root directory. This is the [file](https://maven.apache.org/guides/introduction/introduction-to-the-pom.html) that contains information about the project and configuration details used by Maven to build the project. For instance, if your project depends on library say, junit, just add the following within the dependencies tag. 
```xml
 <dependency>
  <groupId>junit</groupId>
  <artifactId>junit</artifactId>
  <version>4.12</version>
 </dependency>
```

Now, as soon as you trying to compile the project, saying using `mvn compile`, maven will try to find this library from default central repository __http://repo1.maven.org/maven2__. Now how maven knows that? Every pom.xml in the project extends the super pom.xml resided at Maven folder inside `lib/maven-model-builder-3.0.3.jar:org/apache/maven/model/`. This super pom has reference to the central repository. Once the library is found in the central repository, it will be downloaded into your local repository and your project reference to this local repository. Also understand if your local repository already has this library, it will not check in central repository. Know that library has to exactly match as defined in pom file, its groupId, artifactID and Version. This is how every single libraries are recognized in repository.

Now, how your project knows where is the local repository? In your maven installation folder there is a settings.xml file inside conf folder. This is a global file where all application finds, where the location of local repository is, where  alternative remote repositories are, what authentication information are if any to access remote repositories, etc. This is not the file you should carry with your application, however, if your application wants specifics settings like, authentication
 
 



https://maven.apache.org/settings.html
