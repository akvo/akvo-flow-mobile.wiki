This presupposes that you correctly installed the Android SDK have set up your `$PATH` and `sqlite3` installed.

* Tested on nexus 6 with android 7.0 and it works
* Tested on sony experia with android 2.3 and it did not work.
* Only works if app is installed in debug mode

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