## Local machine
* Requirements:
Clone the repo.
Have the Android SDK setup, follow the instructions [in this section](https://github.com/akvo/akvo-flow-mobile#getting-started)

* Configuration:

Update the `app/gradle.properties` with the correct release key info. See https://github.com/akvo/akvo-flow-mobile/blob/develop/app/gradle.properties.template for an example. Get all the fields from the vault, selecting the android tag.

Add `app/sentry.properties` with the following settings:
```sh
defaults.project=flow-android
defaults.org=akvo-foundation
auth.token=[get your token]
```

* Setup environment variables:

```sh
export FLOW_SERVER_CONFIG=FULL_PATH_TO/akvo-flow-server-config
export FLOW_S3_ACCESS_KEY=[get the AWS access key]
export FLOW_S3_SECRET_KEY=[get the AWS secret key]
```
* Deploy
```sh
cd akvo-flow-mobile
git checkout master
util/upload-apk/script/flow-releases.sh akvoflow-xx
```
* Deploy to all instances

The instance can also be omitted and in this case the script will deploy to all instances or you can pass a list of instances in the form "akvoflow-xx akvoflow-yy".
For more info see [README](https://github.com/akvo/akvo-flow-mobile/blob/develop/util/upload-apk/README.md).
If you want to create logs with the release just do for example:
```
util/upload-apk/script/flow-releases.sh |& tee /home/valeria/akvo-flow-mobile-deployment-2.5.2-06-08-2018.log
```

## Travis
Go to https://travis-ci.org/akvo/akvo-flow-mobile/ -> More options -> Trigger builds
1) Select a branch
2) Enter the instructions below into CUSTOM CONFIG:

```sh
script: ./travis/deploy_release.sh akvoflow-uat1
before_script: echo 'before_script skipped'
after_success: echo 'after_success skipped'
```