# Requirements
## Business
* [DONE] Bug: DnDv35 starter pack of fighter contains shield as weapon, instead it should be shield as armor* add saves to DnD5e
  * place next to combat view
  * requires class information about saving throws => database change
  * saves differ from DnDv35 and Pathfinder
  * add button so throw saving throw
* open new installation with DnD5e (change PreferenceServiceImpl.java:46)



## Technical
* [DONE] update dependencies
* [DONE] remove deprecated plugin 'kotlin-android-extensions'
* [DONE] configure Android Studio errors and warnings to 0
* use LazyColumn for RaceList, Class and StarterBoxList
```
    LazyColumn(modifier = modifier) {
        items(items = raceList) { race ->
            RaceCard(assetId = R.drawable.race_dwarf, race = race)
            Divider(color = Color.Black)
        }
    }
```
* remove Backup To Cloud from app test with https://developer.android.com/guide/topics/data/autobackup



# ToDos
* use LazyColumn for RaceList, Class and StarterBoxList
** is it possible to load the bitmaps outside the lazy column (before the loop?)
```
    LazyColumn(modifier = modifier) {
        items(items = raceList) { race ->
            RaceCard(assetId = R.drawable.race_dwarf, race = race)
            Divider(color = Color.Black)
        }
    }
```
** remove scrolling modifier
* Bug: DnD5e the weapon sling has a weight of 0, so it isn't part of the starter packs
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

