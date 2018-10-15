## IntelliJ

Tested on IntellJ 2018.2 

1. Open project from directory WWARN-Maps-Surveyor 
2. Add maven support by right clicking on root, _Add Framework support..._, then select Maven
3. Wait for dependencies to assemble
4. Click _Add configuration_ click the + button, find GWT Configuration
5. Name it, select module SurveyorSimpleDemoApp, select supder dev mode, VM options to -Xmx512m, JRE to 1.8, start page index.html
6. Click ok to save and Run, this should launch default browser on http://127.0.0.1:8888/index.html
