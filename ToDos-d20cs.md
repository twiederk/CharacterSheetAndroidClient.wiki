# Requirements
## Business

## Technical
* [DONE] Deine App ist auf Android 13 (API 33) oder höher ausgerichtet. Du musst die Verwendung von Werbe-IDs in der Play Console deklarieren.
* [DONE] Du musst die Erklärung zur Werbe-ID ausfüllen, bevor du ein App für Android 13 (API 33) veröffentlichen kannst. Wir verwenden diese Erklärung, um Sicherheitsmaßnahmen in der Play Console zu implementieren.
Apps, die auf Android 13 oder höher ausgerichtet sind und bei denen die Werbe-ID verwendet wird, müssen im Manifest die Berechtigung "com.google.android.gms.permission.AD_ID" enthalten
* Diese App ist auf Android 14 oder höher ausgerichtet und deine aktuelle Version der Play Billing Library unterstützt Android 14 nicht. Um die neueste Android-Version verwenden zu können, aktualisiere deine PBL-Version auf 5.2.1 oder 6.0.1 und höher.
* fix errors of inspect code (scope: No SQL)


# To-Dos
* continue with [Launch the purchase flow](https://developer.android.com/google/play/billing/integrate#launch)
* compare Billing with Billing6 line by line
* convert/copy Billing tests to Billing6 tests
* remove old Billing class completely from project
* remove sku completely form project
* read about how to test billing/purchase


# Know-How
* [Werbe-ID](https://support.google.com/googleplay/android-developer/answer/6048248?hl=de)
* [Migrate to Google Play Billing Library 6 from versions 4 or 5](https://developer.android.com/google/play/billing/migrate-gpblv6)
* [Integrate the Google Play Billing Library into your app](https://developer.android.com/google/play/billing/integrate#kotlin)
* [Google Play Billing Samples](https://github.com/android/play-billing-samples)
* [Google Play Billing Library release notes](https://developer.android.com/google/play/billing/release-notes)


# Ideas
