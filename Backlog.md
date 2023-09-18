# Backlog
* Du musst die Erklärung zur Werbe-ID ausfüllen, bevor du ein App für Android 13 (API 33) veröffentlichen kannst. Wir verwenden diese Erklärung, um Sicherheitsmaßnahmen in der Play Console zu implementieren.
Apps, die auf Android 13 oder höher ausgerichtet sind und bei denen die Werbe-ID verwendet wird, müssen im Manifest die Berechtigung "com.google.android.gms.permission.AD_ID" enthalten

## Fast Feedback
* add Google rating API
* add feedback button to sheet
* use [Maoni](http://maoni.rm3l.org/) feedback dialog

## Sheet
* add Battle tab
  * hitpoints
  * init
  * attacks

## Technical
* update dependencies
  * update billing library
* remove one deprecation warning per release (@SuppressWarnings("deprecation"))  
* fix errors of inspect code (scope: No SQL)
* remove warnings of inspect code (scope: No SQL)