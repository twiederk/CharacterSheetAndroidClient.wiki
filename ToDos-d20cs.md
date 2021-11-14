# Requirements
## Business
* add class selection screen with images to character creator
* [DONE] make GitHub repo CharacterSheetAndroidClient public




## Technical
* [DONE] update dependencies
* [DONE] rename CharacterCreateActivity to CharacterCreatorActivity and ComposeActivity
* [DONE] use delegate for properties of view models
* move createCharacter from AbstractCharacterCreatorComposeFragment to CharacterCreatorViewModel: (activity) -> Unit
* remove deprecation warning 
  * AndroidManifest.xml android:allowBackup="true" (https://developer.android.com/guide/topics/data/autobackup)


# ToDos
* add class images to excel files of all game systems
  * DnD5e
    * **check class images of DnD5e in app**
    * **check background of class images**
  * DnDv35
  * Pathfinder
* add class images to sql files of all game systems
  * DnD5e
  * DnDv35
  * Pathfinder
* display different class information depending on game system (composables and inheritance)
* fix ignored tests in framework
* copy sql scripts from framework to CharacterSheetAndroidClient
  * create_database.sql
  * dnd5e_phb_data.sql
  * dndv35_phb_data.sql
  * pathfinder_crb_data.sql
  * pathfinder_apg_data.sql
* add imageId and class images to sql update scripts of all game systems
* Update ClassScreenComposeTest
* fix: getBitmap is implemented twice (Race- and ClassScreenViewModel)
* [Test backup and restore](https://developer.android.com/guide/topics/data/testingbackup)



# Know-How
* [Compose and other libraries](https://developer.android.com/jetpack/compose/libraries)
* [Back up user data with Auto Backup  |  Android Developers](https://developer.android.com/guide/topics/data/autobackup)
* [Test backup and restore](https://developer.android.com/guide/topics/data/testingbackup)
* [Android Espresso Tutorial - Testing Fragment in Isolation](https://youtu.be/4kYiSd2QsRE)
* [Easy Instrumented Tests (UI Tests) for Android in 2021](https://proandroiddev.com/easy-instrumented-tests-ui-tests-for-android-in-2021-2e28134ff309)


# Ideas
* move wiki page Character Creator from d20framework wiki to d20cs wiki
* CharacterCreator should use domain objects not view models
* fab on CharacterListActivity should be green

