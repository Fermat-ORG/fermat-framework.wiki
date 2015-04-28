#Creating Standalone Jar Using Gradle

If you need to create a standalone jar to run some of the functionality of your subproject, including the dependencies that your project is tied to, you can create a Gradle task to handle this requirement.

##Changes in build.gradle

+ You need to add a task of the **type: Jar**, as I use TDD, I like to depend all the build tasks on the execution of the jUnit tests through **dependOn: test** but this is not critical to this task (although highly advised).
+ The **baseName** variable define the prefix name for the jar file that results from this task (to this it's appended the version and the extension *.jar*)
+ Inside the manifest block the most important attribute is the **Main-Class** which needs to point to a class that implements the *public static void main(String args[])* method
+ Inside the **from** block, we do a loop through the compilation dependencies where we collect all the classes and packages inside the dependencies that we define at *compile* level in the dependencies block (at least the *project(':fermat-pip-api')* should be defined inside the build.gradle)
+ We tell this task to also run the standard **jar** task (which does most of the heavy lifting when it comes to compiling and assembling the classes of our src dir)

```gradle
task fatJar(type: Jar, dependsOn: test) {
    baseName = project.name + '-with-dependencies'

    manifest {
        attributes 'Implementation-Title': 'Standalone Jar Prototype', 
                   'Implementation-Version': version,
                   'Main-Class': 'com.bitdubai.fermat_p2p_plugin.layer._9_communication.cloud_server.developer.bitdubai.version_1.runners.SimpleRunner'
    }

    from {
        configurations.compile.collect {
            it.isDirectory() ? it : zipTree(it)
        }
    }

    with jar
}
```

##Running the Standalone Jar

In order to execute this task we put ourselves in the subdirectory of our project, where the build.gradle is located and we use the following instruction through the command line
```bash
gradle fatJar
```
This runs the build of the project and creates the jar inside the subfolder **build/libs**. 

We can run this jar using the standard java instruction
```bash
cd build/libs
java -jar subproject-with-dependencies-1.0.jar 
```
This executes the *main* method in the class that you have defined as the **Main-Class** of the jar

Authors
---
Jorge Gonzalez jorgeejgonzalez@gmail.com
