In the root module remove the build folder from the excluded folders and add every subfolder except the generated folder.
![](https://i.imgur.com/nvjNWJt.png)

In the javasteam_main module add the generated folder as a content root and add source/proto/main/java as a source folder.
![](https://i.imgur.com/FhzbuOD.png)

Unfortunately this resets everytime gradle refreshes (e.g. editing build.gradle) so you have to redo these steps.