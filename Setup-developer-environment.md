# IntelliJ

1. Clone fagi
- git clone https://github.com/miniwolf/Fagi.git
2. Open IntelliJ and click "Open"
3. Select the build.gradle.kts file in the root of the project folder

## Requirements
1. OpenJDK 21
- Remember to setup the SDK in Project Structure
- Also go to gradle settings and select "Project SDK" as Gradle JVM. This ensures that gradle and intellij uses the same JDK.

## Dependencies needed
1. fagiClient
- shared
2. fagiServer
- shared
3. shared

## Resource folder
`fagiClient/src/main/resources`