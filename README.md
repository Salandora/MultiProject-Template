# MultiProject Template
This project provides a Gradle project template that can contain multiple MultiLoader mods 

## Getting Started

### IntelliJ IDEA
This guide will show you how to import the MultiProject Template into IntelliJ IDEA.

1. Clone or download this repository to your computer.
2. Configure the project by setting the properties in the gradle.properties file. You will also need to change the rootProject.name property in settings.gradle, this should match the folder name of your project, or else IDEA may complain.
3. Open the template's root folder as a new project in IDEA. This is the folder that contains this README.md file and the gradlew executable.
4. If your default JVM/JDK is not Java 21 you will encounter an error when opening the project. This error is fixed by going to File > Settings > Build, Execution, Deployment > Build Tools > Gradle > Gradle JVM and changing the value to a valid Java 21 JVM. You will also need to set the Project SDK to Java 21. This can be done by going to File > Project Structure > Project SDK. Once both have been set open the Gradle tab in IDEA and click the refresh button to reload the project.
5. Open your Run/Debug Configurations. Under the Application category there should now be options to run Fabric and NeoForge projects. Select one of the client options and try to run it.
6. Assuming you were able to run the game in step 5 your workspace should now be set up.

## Adding new mods
This guide will show you how to add new MultiLoader mods.

1. Switch to the `modules` directory.
2. Use the [MultiLoader-Template](https://github.com/Salandora/MultiLoader-Template) repository to create a new mod.
3. Make sure to add the new project to `settings.gradle`.
4. Reload the project in IntelliJ.