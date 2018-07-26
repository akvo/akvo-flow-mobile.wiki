## Local machine
* Setup environment variables:
```sh
export FLOW_MOBILE=FULL_PATH_TO/akvo-flow-mobile
export FLOW_DEPLOY_JAR=FULL_PATH_TO/akvo-flow-mobile/util/upload-apk/build/libs/deploy-1.0.jar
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
The instance can also be omitted and in this case the script will deploy to all instances and you can pass a list of instances in the form "akvoflow-xx akvoflow-yy".
For more info see [README](https://github.com/akvo/akvo-flow-mobile/blob/develop/util/upload-apk/README.md).

## Travis
Go to https://travis-ci.org/akvo/akvo-flow-mobile/ -> More options -> Trigger builds
params
script: ./travis/deploy_release.sh akvoflow-uat1
before_script: echo 'before_script skipped'