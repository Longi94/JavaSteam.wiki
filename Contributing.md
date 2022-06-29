## Generate Classes

If you are looking to contribute to the project or just simply look around in the source code, you might notice a lot of imports and functions are not resolved within your IDE. While doing a full build (`./gradlew build -x signArchives`) works fine to generate classes, it could take more time depending on your development setup. 


Simply run `./gradlew generateProto generateSteamLanguage` to generate a new copy of Protobufs and SteamLanguage files. Your IDE should find the missing classes and clear any warnings after.