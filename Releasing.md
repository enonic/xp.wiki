# Releasing

Go trough the following procedures to release Enonic XP: 

1. Make sure you do not have uncommitted code (`git status`)
1. Switch to the master branch (`git checkout master`)
1. Pull latest changes from remote (`git pull`)
1. Build the code using the clean option (`gradlew clean build``)
1. Update `gradle.properties` with the release version
1. Commit the changes with release message (`git commit -m "Released vX.X.X"`)
1. Tag the release (`git tag vX.X.X`)
1. Publish the artifacts to remote repository (`gradlew clean build publish`)
1. Update `gradle.properties` with next snapshot version
1. Commit the changes with next snapshot message (`git commit -m "Updated to next snapshot version"`)
1. Push the changes (with tags) to github (`git push origin master --tags`)


