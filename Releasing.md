# Before release

Please consult our ISO documentation about the general procedures.

# Releasing a production release

Go trough the following procedures to release Enonic XP: 

1. Make sure you do not have uncommitted code (`git status`)
1. Switch to the release branch (`git checkout <branch>`)
1. Pull latest changes from remote (`git pull`)
1. Build the code using the clean option (`./gradlew clean build`)
1. Update `gradle.properties` with the release version
1. Commit the changes with release message (`git commit -am "Released vX.X.X"`)
1. Tag the release (`git tag vX.X.X`)
1. Publish the artifacts to remote repository (`./gradlew clean build uploadArchives --refresh-dependencies` / `publish`)
1. Update `gradle.properties` with next snapshot version
1. Commit the changes with next snapshot message (`git commit -am "Updated to next SNAPSHOT version"`)
1. Push the changes (with tags) to github (`git push origin <branch> --tags`)
1. Merge changes to master

# Releasing a milestone or release candidate
Milestone and release candidate releases can use a simplified procedure.

1. Make sure you do not have uncommitted code (`git status`)
1. Switch to the release branch (`git checkout <branch>`)
1. Pull latest changes from remote (`git pull`)
1. Tag the release (`git tag vX.X.X-[RC/M/B]Y`)
1. Build release and publish to remote repository (`./gradlew -Pversion=X.X.X-[RC/M/B]Y clean build uploadArchives`)  - (`publish` for 7.0 and apps.)
1. Push the changes (with tags) to github (`git push origin <branch> --tags`)

# Update changelog for tag
Add release notes to the release tag in GitHub.

1. Set the release-title to `Enonic XP <release version>`
1. Generate the changelog from GitHub using the {{generate-changelog}} command in the "release-tools" project.
1. Read through and verify that all entries should be there.
1. Copy the resulting changelog file to the release tag.

# After production releases

When the release is done, we have to update the following:

1. Update the documentation in [xp-doc](https://github.com/enonic/xp-doc). Please consult the release document there.
1. Write a release notification on our public boards.

