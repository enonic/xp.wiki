# Releasing

Go trough the following procedures to release Enonic XP: 

# Make sure you do not have uncommitted code (`git status`)
# Switch to the master branch (`git checkout master`)
# Pull latest changes from remote (`git pull`)
# Build the code using the clean option (`gradlew clean build``)
# Update `gradle.properties` with the release version
# Commit the changes with release message (`git commit -m "Released vX.X.X"`)
# Tag the release (`git tag vX.X.X`)
# Publish the artifacts to remote repository (`gradlew clean build publish`)
# Update `gradle.properties` with next snapshot version
# Commit the changes with next snapshot message (`git commit -m "Updated to next snapshot version"`)
# Push the changes (with tags) to github (`git push origin master --tags`)


