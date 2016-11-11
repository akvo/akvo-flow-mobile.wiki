This presupposes that you correctly installed the Android SDK and set up your `$PATH` and `sqlite3` installed

`adb shell`

`run-as org.akvo.flow`

`chmod 777 databases`

`chmod 777 databases/surveydata`

`exit`

`cp /data/data/org.akvo.flow/databases/surveydata /sdcard`

`exit`

`adb pull /sdcard/surveydata`

`sqlite3 surveydata`

examples of commands to use:

`.tables`

`.help`

`.schema tablename`