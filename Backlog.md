# Backlog
* Du musst die Erklärung zur Werbe-ID ausfüllen, bevor du ein App für Android 13 (API 33) veröffentlichen kannst. Wir verwenden diese Erklärung, um Sicherheitsmaßnahmen in der Play Console zu implementieren.
Apps, die auf Andriod 13 oder höer ausgerichtet sind und bei denen die Werbe-ID verwendet wird, müssen im Manifest die Berechtigung "com.google.android.gms.permission.AD_ID" enthalten

## Fast Feedback
* add Google rating API
* add feedback button to sheet
* use [Maoni](http://maoni.rm3l.org/) feedback dialog


## Technical
* update dependencies
  * update billing library
* remove one deprecation warning per release (@SuppressWarnings("deprecation"))  