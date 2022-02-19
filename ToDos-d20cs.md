# Requirements
## Business
* add spells to DnD5e
  * KnownSpellPageFragment
  * SpellSlotPageFragment
* Bug fix: Fixed proficiency bonus calculation for character level 4, 8, 12, 16 and 20.



## Technical
* remove one deprecation warning per release (@SuppressWarnings("deprecation"))
* update dependencies
* add firebase to CharacterCreater Activity and its screens (Class, Race, Appearance, AbilityScores, Equipment).



# ToDos
* remove enum Range
* remove AbstractAndroidDisplayService.getDisplayRange
* KnownSpellPageFragment
  *  add bard spells
  *  add cleric spells
  *  add druid spells
  *  add paladin spells
  *  add ranger spells
  *  add sorcerer spells
  *  add warlock spells
  *  add wizard spells
  *  required by SpellSlotPageFragment
  *  requires update of rules in SpellService
* SpellSlotPageFragment
  *  required by KnownSpellPageFragment
  *  requires update of rules in SpellService
* check display of spells containing tables in description
* use latest stable version of d20framework



# Know-How
* [Jetpack Compose State Guideline](https://medium.com/@takahirom/jetpack-compose-state-guideline-494d467b6e76)
* [Correlating Jetpack Compose Side Effects](https://medium.com/mobile-app-development-publication/correlating-jetpack-compose-side-effects-6cb1a1d54193)
* [Introducing Compose for Desktop | Brighton Kotlin](https://www.youtube.com/watch?v=q8G6nzGhSEE)
* [HTTP Client - Secret Weapon for Web Service Testing](https://www.youtube.com/watch?v=VMUaOZ6kvJ0)
* [5e SRD](https://www.5esrd.com/)
* [Best FREE Game Development Tools 2022](https://www.youtube.com/watch?v=fdLgLoOLdjs)
* [HttpMessageNotWritableException: No Converter for [class …] With Preset Content-Type](https://www.baeldung.com/spring-no-converter-with-preset)
* [Android Testing - Write better tests with the new testing guidance](https://android-developers.googleblog.com/2022/02/write-better-tests-with-new-testing.html?m=1)



# Ideas
* add feedback button to CharacterListActivity
* contact Timothy (Styx <timm3r5@gmail.com>) and ask about streaming
