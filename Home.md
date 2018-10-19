## Welcome to the WWARN-Maps-Surveyor wiki!

### Prerequisites 
Maven installed, latest firefox/chrome browser installed

### Build
To begin using the project clone the repository and work on the sample project.

```
 git clone https://github.com/WorldwideAntimalarialResistanceNetwork/WWARN-Maps-Surveyor.git
 cd WWARN-Maps-Surveyor/
 mvn -DskipTests
 cd SurveyorSimpleDemoApp/
 mvn clean verify org.codehaus.cargo:cargo-maven2-plugin:run
```
Open sample project by navigating to 
```
 http://localhost:8080/SurveyorSimpleDemoApp-<version>/
```

