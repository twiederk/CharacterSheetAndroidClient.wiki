# Requirements
## Business
* [DONE] add class selection screen with images to character creator
* [DONE] make GitHub repo CharacterSheetAndroidClient public




## Technical
* [DONE] update dependencies
* [DONE] rename CharacterCreateActivity to CharacterCreatorActivity and ComposeActivity
* [DONE] use delegate for properties of view models
* [DONE] AndroidManifest.xml android:allowBackup="true"
* move createCharacter from AbstractCharacterCreatorComposeFragment to CharacterCreatorViewModel: (activity) -> Unit



# ToDos
* fix: getBitmap is implemented twice (Race- and ClassScreenViewModel)
* move createCharacter from AbstractCharacterCreatorComposeFragment to CharacterCreatorViewModel: (activity) -> Unit
* DoD
* Release



# Know-How
* [Compose and other libraries](https://developer.android.com/jetpack/compose/libraries)
* [Back up user data with Auto Backup | Android Developers](https://developer.android.com/guide/topics/data/autobackup)
* [Test backup and restore](https://developer.android.com/guide/topics/data/testingbackup)
* [Android Espresso Tutorial - Testing Fragment in Isolation](https://youtu.be/4kYiSd2QsRE)
* [Easy Instrumented Tests (UI Tests) for Android in 2021](https://proandroiddev.com/easy-instrumented-tests-ui-tests-for-android-in-2021-2e28134ff309)


# Ideas
* move wiki page Character Creator from d20framework wiki to d20cs wiki
* CharacterCreator should use domain objects not view models
* fab on CharacterListActivity should be green
* Remove Backup To Cloud from app test with https://developer.android.com/guide/topics/data/autobackup

