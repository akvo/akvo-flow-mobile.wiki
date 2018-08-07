1) Go over all the issues with `Ready for release` label and assign them either of these labels:

* New and noteworthy
* Resolved issues

Make sure all the issues have the release milestone assigned.

2) In your project go to utils/scripts

3) Update the milestone in the release_notes.py script

4) Run python release_notes.py

5) Inside the file temp.md you will have the issues already classified, copy all the to RELEASE_NOTES.md

6) Update the description for each issue, if needed