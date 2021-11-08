* create branch for next release
* version
  * update versionName with -SNAPSHOT in build.gradle(app)
  * update versionCode in build.gradle(app)
* release notes
  * strings.xml: add new string resource to end of Release Notes list
  * ReleaseNotes.kt: add new entry to releaseNotes array
  * ReleaseNotesKoinTest.kt: increase oldVersion in act of test
* push to GitHub