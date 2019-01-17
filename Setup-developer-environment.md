# IntelliJ

1. Clone fagi
- git clone https://github.com/miniwolf/Fagi.git
2. Open IntelliJ and click Import Project
3. Select the directory that was cloned into

## Requirements
1. OpenJDK 11
- Remember to setup the SDK in Project Structure

## Setting up Module Project Structure
1. fagiClient
- root/fagiClient
2. fagiServer
- root/fagiServer
3. shared
- root/shared
4. test
- root/test

## Libraries to create
1. external/javafx/<your platform>/lib/
- Needed for `fagiClient`, `test`
2. external/gson-2.7.jar
- Needed for `fagiServer`, `shared`
3. test/lib
- Needed for `test`

## Dependencies needed
1. fagiClient
- shared
2. fagiServer
- shared
3. shared
4. test
- fagiClient, shared

## Resource folder
`fagiClient/resources`