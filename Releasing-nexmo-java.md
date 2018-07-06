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

### Create a `x.y.z-release` branch off of `develop`.
```
git checkout -b x.y.z-release develop
```
On Release Branch:
* Ensure the `README.md` is up-to-date.
* Update `CHANGELOG.md` with any changes, and set the version number.
* Run `gradle clean test`
* `git commit` updates to `README.md` and `CHANGELOG.md`
* Run `bumpversion [major|minor|patch]`
* `git push -u origin x.y.z-release` (optional)

### Merge to `master`
```
git checkout master
git merge --no-ff x.y.z-release
git push
```
### Tag the Release
Bumpversion will automatically tag the release but it doesn't necessarily pick the correct commit.
```
git tag -f vx.y.z
git push --tags
```

### Merge Into `develop`
```
git checkout develop
git merge --no-ff x.y.z-release
git push
```

## Prepare the Release on GitHub
* Edit the tag within [Releases](https://github.com/Nexmo/nexmo-java/releases) and publish the release so it's marked as `latest` on the releases page
* Run `gradle zip`
* Attach the `client-x.y.z.zip` and `client-x.y.z-javadoc.jar`

## Make The Release

* `gradle uploadArchives`
* If the release is not a snapshot release:
  * Go to [Sonatype dashboard](https://oss.sonatype.org/) and Promote + Release the dependency

## Publish the Javadoc

I use [these instructions](https://vaadin.com/blog/-/blogs/host-your-javadoc-s-online-in-github) but the last step doesn't work - it requires a force-push.

## Write a Blog Post (maybe)

... so that people know what you're up to!