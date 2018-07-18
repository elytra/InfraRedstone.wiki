InfraRedstone is hosted on the Elytra maven. To add InfraRedstone to a project, add this to your repositories in build.gradle: 
```gradle
maven {
    url 'https://repo.elytradev.com/'
}
```
Then, in your build.gradle dependencies, add:
```gradle
deobfCompile 'com.elytradev.infraredstone-<minecraft version>-<InfraRedstone version>+'
```
Lastly, run `gradlew setupDecompWorkspace` from your command line, and InfraRedstone should be ready to develop with!