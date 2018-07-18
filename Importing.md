Currently, InfraRedstone is not accessible in a maven, though that may change. To add InfraRedstone to a project, first create a /libs folder in your development environment and add the InfraRedstone .jar to it. In your build.gradle repositories, add: 

```gradle
flatDir {
    dirs 'libs'
}
```
Lastly, in your build.gradle dependencies, add:
```gradle
compile name: 'InfraRedstone-<version>'
```
Then, run `gradlew setupDecompWorkspace` from your command line, and InfraRedstone should be ready to develop with!