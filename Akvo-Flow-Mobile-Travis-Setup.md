The Travis commands can be found [here](https://github.com/akvo/akvo-flow-mobile/blob/develop/.travis.yml).

## Encrypted settings and keys
Most commands are pretty straight forward but more explaining is needed about the `build_config.enc`. Encrypted zip archive contains:
* `app/survey.properties`

    Right now this is the survey.properties file from uat1 dashboard.
* `sentry.properties`

    Contains the sentry keys and setup and can be obtained in their website.
* `.env.default`

    Contains the values for `SLACK_URL` and `CRASHLYTICS_API_TOKEN`
* `app/fieldsurvey-release.keystore`

    This is the release keystore.
* `app/gradle.properties`

    The paths for the the keystore, [here is an example](https://github.com/akvo/akvo-flow-mobile/blob/develop/app/gradle.properties.template).
* `akvoflowapp-firebase-adminsdk-48ycx-c664041e03.json`

    This file can be obtained from the Firebase console.

If you need to add more files or modify them, you will have to create a new file and follow the instructions from Travis [here](https://docs.travis-ci.com/user/encrypting-files/#encrypting-multiple-files). Most of the keys and the keystore can be found in our usual password vault.