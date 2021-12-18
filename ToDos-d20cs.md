# Requirements
## Business
* [DONE] Bug: DnDv35 starter pack of fighter contains shield as weapon, instead it should be shield as armor
* [DONE] open new installation with DnD5e (change PreferenceServiceImpl.java:46)
* [DONE] add saves to DnD5e
* [DONE] update copyright in app
* update copyright in homepage



## Technical
* [DONE] update dependencies
* [DONE] remove deprecated plugin 'kotlin-android-extensions'
* [DONE] configure Android Studio errors and warnings to 0




# ToDos
* Bug: In table charakter the columns fort_misc_mod, ref_misc_mod and will_misc_mod still exist in updated databases
  * This causes an error when creating a character in DnDv35, because the columns can't be null
  * Solution copy and rename table (see below)
    1. Create new table
    2. Copy data
    3. Drop old table
    4. Rename new into old 
* send Know-How links to OnlineKnowHowList project
* move ideas to backlog (C:\Daten\projects\DnDFramework\Projektmanagement\d20cs_Backlog.docx)
* update copyright in homepage
* Publish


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
* DnDv35 and Pathfinder: Saves doesn't match attributes (see AbstractRuleServiceImpl.getSaveAttributeModifier)
  * Fortitude(Strength) => Constitution
  * Reflex(Dexterity) => Dexterity
  * Will(Constitution) => Wisdom
* Bug: ClassScreen crashes when attribute of save is not supported by game system. Example: Save.CHARISMA for DnDv35
* Bug: Race- and ClassScreen talkes long to render when another item is selected

