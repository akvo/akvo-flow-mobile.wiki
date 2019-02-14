## Local machine
### Requirements
Clone the repo.
Have the Android SDK setup, follow the instructions [in this section](https://github.com/akvo/akvo-flow-mobile#getting-started)

### Configuration

Update the `app/gradle.properties` with the correct release key info. See https://github.com/akvo/akvo-flow-mobile/blob/develop/app/gradle.properties.template for an example. Get all the fields from the vault, selecting the android tag.

Add `sentry.properties` at the root of the project with the following settings:
```sh
defaults.project=flow-android
defaults.org=akvo-foundation
auth.token=[get your token]
```

In order to get an auth token from sentry you need an account, once you have it, [go here](https://sentry.io/settings/account/api/auth-tokens/) to create a token, leave the pre-selected permissions.

### Optimize gradle
Add `gradle.properties` at the root of the project.
This is the content of my file and speeds up the builds by 50% from the default settings:
```
org.gradle.jvmargs=-Xmx2048m
org.gradle.daemon=true
org.gradle.parallel=true
org.gradle.configureondemand=true
org.gradle.caching=true
```

### Setup environment variables:

```sh
export FLOW_SERVER_CONFIG=FULL_PATH_TO/akvo-flow-server-config
export FLOW_S3_ACCESS_KEY=[get the AWS access key]
export FLOW_S3_SECRET_KEY=[get the AWS secret key]
```
You will find those keys in the vault.
### Deploy
```sh
cd akvo-flow-mobile
git checkout master
util/upload-apk/script/flow-releases.sh akvoflow-xx
```
The instance param can also be omitted and in this case the script will deploy to all instances or you can pass a list of instances in the form "akvoflow-xx akvoflow-yy".
For more info see [README](https://github.com/akvo/akvo-flow-mobile/blob/develop/util/upload-apk/README.md).

### Deploy a release
#### Release notes
Create an issue for release notes, then [follow these instructions](https://github.com/akvo/akvo-flow-mobile/wiki/Automated-app-release-notes) to add release note to the release branch. Commit and Push.
#### Tagging
Tag the release with your GPG key. Here is an example for linux:
```sh
git tag -s v2.5.2 -m "Akvo Flow app v2.5.2 - Haptic Hazel"
```
Push the tag
#### Merge
Merge with master with `--no--ff`  flag, then merge master into develop

#### Release
Draft a release on github selecting the created tag and copying the release notes section

Release to all instances for exmaple version 2.5.2 with the date 06/08/2018:
```
util/upload-apk/script/flow-releases.sh |& tee /home/valeria/akvo-flow-mobile-deployment-2.5.2-06-08-2018.log
```
Once the deploy finishes, you need to check the log file for errors.
- Open the log file and count the number of "generating apk version"
- Count the number of "New APK version successfully stored in GAE for instance"
if both numbers match, you are all set. Otherwise scan the file for "Error ". You may find for example
"Error updating APK version in GAE for akvoflow-xx". Go to the instances log spreadsheet and make sure that instance is disabled. If not disabled, you need to retry deploying to that instance
```
util/upload-apk/script/flow-releases.sh akvoflow-xx
```
Repeat the same until all enabled instances are successfully deployed
## Travis
There are 2 ways to do this:
### Option 1
Use this script:
https://gist.github.com/valllllll2000/a4aecfb76f2edf8153514a41a9a1cdd7
follow the instructions in the script comments.

### Option 2
It would probably be too slow to release lots of instances this way as builds on travis are slower.
Go to https://travis-ci.org/akvo/akvo-flow-mobile/ -> More options -> Trigger builds
1) Select a branch
2) Enter the instructions below into CUSTOM CONFIG:

```sh
script: ./travis/deploy_release.sh akvoflow-uat1
before_script: echo 'before_script skipped'
after_success: echo 'after_success skipped'
```