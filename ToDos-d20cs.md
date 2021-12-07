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
  * Combat Panel is to large, because of the text: "Proficiency bonus" => "Proficiency"
  * fix color of odd and even rows
  * check button to perform a save
  * display fortitude, reflex and will in DnDv35SavePanel with proper label and only the three saves
  * display saves of DnD5e in activity which modifies the saves
  * fix display of saves in ClassScreen of DnDv35 (ClassScreenComposeTest.display_classScreenDnDv35())
* support attribute bases saves in class administration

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
* DnDv35 and Pathfinder: Saves doesn't match attributes: Fortitude(Strength) => Constitution, Reflex(Dexterity) => Dexterity, Will(Constitution) => Wisdom (see AbstractRuleServiceImpl.getSaveAttributeModifier)
