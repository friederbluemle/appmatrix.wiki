The entire app versioning logic (for `versionName` and `versionCode`) is fully automated using Gradle scripts and Git tags.

## Prerequisites

1. Signed tag creation requires you to [setup GPG and install your personal key][3]
- Download the [gitlog-to-changelog][5] script and make it available on `PATH` or the root project directory
- Optionally, follow the one-time instructions to [create a signed release build][4]

## Step-by-step for a new version

Generally, the following steps should be followed to tag and create a new build, generate a changelog, and upload it to Google Play:

#### Create new apks

1. Decide what the new version name should be. Follow [Semantic Versioning][6]. For the following example we assume the **new version** will be called `1.2.3`
- Make sure you are on the `master` branch and `HEAD` reflects the state of the repository for the new version
- Create an **annotated and signed** tag for the new version: `git tag -sm"1.2.3" v1.2.3` - Note that the tag *name* has a `v` prefix, but the tag *message* does not (see [StackOverflow][9]).
- `./gradlew clean build` - this will create a release and a debug build for the new version, located in `app/build/outputs/apk`, e.g. `appmatrix-debug-1.2.3.apk` and `appmatrix-release-1.2.3.apk`.

#### Changelog

Generate a changelog using `gitlog-to-changelog`. In the following command, use the **previous version** (meaning: "all commits between the previous version `1.2.2` and now")

    gitlog-to-changelog -- --no-merges v1.2.2..

#### Push tags

The newly created tag is a regular Git object that needs to be pushed explicitly:

    git push --tags origin

This should be done immediately after making a versioned artifact (excluding local snapshot builds) available through any channel.

#### Publishing to Google Play

1. Log in to the [Google Play Developer Console][8], and select the **AppMatrix** app
- Click **APK**, then **Upload new APK to Production**
- Select the signed release build (e.g. `app/build/outputs/apk/appmatrix-release-1.2.3.apk`) and click **publish**

#### ProGuard deobfuscation files

Immediately after publishing a new release build on Google Play, make sure to also upload the [ProGuard][10] deobfuscation file (usually located under `app/build/outputs/mapping/release/mapping.txt`) to the Developer Console under **Crashes & ANRs -> Deobfuscation Files**.

## Creating a signed release build

These steps are optional. All testing and development can be done using the debug build.

1. Obtain `release.keystore`
- `cp release.properties.sample release.properties`
- Modify `release.properties` and insert keystore path and passwords
- `./gradlew build` will now build a signed release apk (in a addition to the debug apk)

[3]: https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work
[4]: #creating-a-signed-release-build
[5]: http://git.savannah.gnu.org/gitweb/?p=gnulib.git;a=blob_plain;f=build-aux/gitlog-to-changelog
[6]: http://semver.org/
[8]: https://play.google.com/apps/publish
[9]: http://stackoverflow.com/questions/21639437/git-flow-release-branches-and-tags-with-or-without-v-prefix
[10]: https://developer.android.com/studio/build/shrink-code.html
