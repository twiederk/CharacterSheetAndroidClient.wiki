# Requirements
## Business
* [DONE] Bug: DnDv35 starter pack of fighter contains shield as weapon, instead it should be shield as armor
* [DONE] open new installation with DnD5e (change PreferenceServiceImpl.java:46)
* add saves to DnD5e



## Technical
* [DONE] update dependencies
* [DONE] remove deprecated plugin 'kotlin-android-extensions'
* [DONE] configure Android Studio errors and warnings to 0




# ToDos
* In DnDv35SaveEditPanelEspressoTest check if attributes intelligence, wisdom and charisma are hidden.
* EditSaveActivity
  * DRY: DnD5e- and DnDv35SaveEditPanel (use AbstractSaveEditPanel)
  * DnD5e
    * rename base column to prof
    * display proper proficiency in former base column
  * DnDv35
    * display proper save names fortitude, reflex and will
    * check if proper attributes are displayed
    * check if modifier is saved to proper save_attribute column
* display fortitude, reflex and will on DnDv35 DieRoll
* display fortitude, reflex and will in ClassScreen for DnDv35
  * fix ClassScreenComposeTest.display_classScreenDnDv35()
* support attribute bases saves in class administration
* DnDv35 and Pathfinder: Saves doesn't match attributes: Fortitude(Strength) => Constitution, Reflex(Dexterity) => Dexterity, Will(Constitution) => Wisdom (see AbstractRuleServiceImpl.getSaveAttributeModifier)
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
