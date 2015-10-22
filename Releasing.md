# Before release

Please consult our ISO documentation about the general procedures.

# Releasing

Go trough the following procedures to release Enonic XP: 

1. Make sure you do not have uncommitted code (`git status`)
1. Switch to the master branch (`git checkout master`)
1. Pull latest changes from remote (`git pull`)
1. Build the code using the clean option (`./gradlew clean build`)
1. Update `gradle.properties` with the release version
1. Commit the changes with release message (`git commit -m "Released vX.X.X" -a`)
1. Tag the release (`git tag vX.X.X`)
1. Publish the artifacts to remote repository (`./gradlew clean build uploadArchives`)
1. Update `gradle.properties` with next snapshot version
1. Commit the changes with next snapshot message (`git commit -m "Updated to next snapshot version" -a`)
1. Push the changes (with tags) to github (`git push origin master --tags`)

# Update changelog for tag

1. Add release notes to the release tag in GitHub.
1. Set the release-title to `Enonic XP X.X.X`
1. Copy unreleased changelog from wiki markup to release tag and remove unused sections.
1. Remove the unreleased changelog in wiki and update the versionlist on github wiki.

# After release

When the release is done, we have to update the following:

1. Update the documentation in [xp-doc](https://github.com/enonic/xp-doc). Please consult the release document there.
1. Update our web-pages so that it points to the current release.
1. Write a release notification on our public boards.

