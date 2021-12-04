# Requirements
## Business
* [DONE] Bug: DnDv35 starter pack of fighter contains shield as weapon, instead it should be shield as armor
* [DONE] open new installation with DnD5e (change PreferenceServiceImpl.java:46)
* add saves to DnD5e
  * place next to combat view
  * requires class information about saving throws => database change
  * saves differ from DnDv35 and Pathfinder
  * add button so throw saving throw




## Technical
* [DONE] update dependencies
* [DONE] remove deprecated plugin 'kotlin-android-extensions'
* [DONE] configure Android Studio errors and warnings to 0




# ToDos
* add saves to DnD5e
  * rename columns in charakter table
    * str_misc_mod  INTEGER NOT NULL,
    * dex_misc_mod  INTEGER NOT NULL,
    * con_misc_mod  INTEGER NOT NULL,
  * add columns in charakter table
    * int_misc_mod  INTEGER NOT NULL,
    * wil_misc_mod  INTEGER NOT NULL,
    * cha _misc_mod  INTEGER NOT NULL,
  * all columns should have default 0
  * copy sql scripts to app project (create_database.sql)
  * update dndv35_phb_character.sql with INSERT INTO charakter statement of Belvador
  * add saves to DnD5e excel
  * update sql scripts of DnD5e, Dndv35 and Pathfinder
  * update class SqlCharacterDao with renamed and added columns
  * test update script within unit test DnD5eDatabaseTest
    * drop old unit test DnD5eDatabaseTest.getImageId_updateDatabaseWithCustomImage_customImagesHasUpdatedId
  * create real SQLite database to fix unit test DnDv35DatabaseTest.getAllCharacters_loadDataFromRealDatabase_dataLoaded
  * class Saves stores saves in a generic map<Save,Int>
  * place next to combat view
  * requires class information about saving throws => database change
  * saves differ from DnDv35 and Pathfinder
  * add button so throw saving throw
  * display saves in ClassScreen of DnD5e
  * fix display of saves in ClassScreen of DnDv35 (ClassScreenComposeTest.display_classScreenDnDv35())
* copy create_database.sql, dnd5e_phb_data.sql, dndv35_phb_data.sql, pathfinder_crb_data.sql to d20cs raw directory
  * drop table in update scripts for dnd5e, dndv35 and pathfinder

* use latest stable version of d20framework
  * DoD of d20framework
  * Release d20framework


# Know-How
* [A Compose state of mind: Using Jetpack Compose's automatic state observation](https://www.youtube.com/watch?v=rmv2ug-wW4U)
* [Jetpack Compose basics code-along](https://www.youtube.com/watch?v=k3jvNqj4m08)
* [Pair Programming – The Most Extreme XP Practice](https://www.davefarley.net/?p=214)
* [Migrate from Kotlin synthetics to Jetpack view binding](https://developer.android.com/topic/libraries/view-binding/migration#groovy)
* [3D Dungeon Code Walkthrough in Under 15 Minutes - Godot 3.4](https://www.youtube.com/watch?v=6yqObNCkiiY&list=WL&index=2)
* [3D Dungeon Source Code](https://github.com/uheartbeast/3d-dungeon)



# Ideas
* use LazyColumn for StarterBoxList
* remove Backup To Cloud from app test with https://developer.android.com/guide/topics/data/autobackup

