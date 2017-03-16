## For The First Time

For security reasons, releases to Maven Central may only be made by Nexmo employees. If you are a Nexmo employee, and you want to make a release, please contact [@Judy2k](@judy2k) (Mark Smith) or another member of the Developer Relations team first!

In order to release, you must first have the correct GPG keys. These should be unzipped into the directory `publishing` under `nexmo-java.

Then create a file called `gradle.properties` and populate it with the following:

```properties
signing.keyId=67345417
signing.password=PASSWORD_GOES_HERE
signing.secretKeyRingFile=./publishing/secring.gpg

maven.username=USERNAME_GOES_HERE
maven.password=PASSWORD_GOES_HERE
```

## Release Checklist:

* Create a `x.y.z-release` branch.
* Increment version number according to SemVer (Bumpversion is not working correctly right now, but check `.bumpversion` for the list of locations where the version number must be updated!)
* Ensure the `README.md` is up-to-date.
* Update `CHANGELOG.md` with any changes, and set the version number.
* Run `gradle clean test`
* `git commit` and `git push`. Wait until all tests pass on Travis!
* Merge the PR to **master**.
* Pull the new master commit.
* Tag the release with the new version number: `git tag 'vX.Y.Z'`
* Push the release tag to GitHub: `git push --tags`

## Make The Release

* `gradle uploadArchives`
* If the release is not a snapshot release:
  * Go to [Sonatype dashboard](https://oss.sonatype.org/) and Promote + Release the dependency

## Publish the Javadoc

I use [these instructions](https://vaadin.com/blog/-/blogs/host-your-javadoc-s-online-in-github) but the last step doesn't work - it requires a force-push.

## Write a Blog Post (maybe)

... so that people know what you're up to!