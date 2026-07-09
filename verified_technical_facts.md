# Misbaha: Verified Technical Facts Report

This report presents a structured analysis of the **Misbaha** application source code. It contains **only verified technical facts** directly extracted from the codebase with exact file references.

---

### 1. Permissions Used
No permissions are explicitly declared in the application's source manifest [AndroidManifest.xml](file:///d:/Fresh%20Projects/Tasbih%20counter/android/app/src/main/AndroidManifest.xml).
However, during the Gradle build process, the following permissions are merged into the final APK from the `google_mobile_ads` SDK:
* `android.permission.INTERNET` (Injected automatically to make ad requests)
* `android.permission.ACCESS_NETWORK_STATE` (Injected automatically to check connectivity status before fetching ads)
* `com.google.android.gms.permission.AD_ID` (Injected automatically to access the Android Advertising ID for tracking and ad delivery)

### 2. SDKs Used
The project utilizes the following SDKs, declared as dependencies in [pubspec.yaml](file:///d:/Fresh%20Projects/Tasbih%20counter/pubspec.yaml#L30-L47):
* **Flutter SDK**: Core UI and engine layer.
* **Google Mobile Ads (AdMob) SDK** (`google_mobile_ads: ^8.0.0`): Serves advertisements.
* **Google Fonts SDK** (`google_fonts: ^8.1.0`): Loads UI fonts.
* **Shared Preferences SDK** (`shared_preferences: ^2.5.5`): Local key-value database.
* **Audio Players SDK** (`audioplayers: ^6.6.0`): Plays local audio assets.
* **Share Plus SDK** (`share_plus: ^10.1.4`): Shares JSON backup files via system share sheet.
* **File Picker SDK** (`file_picker: ^8.3.7`): Imports local JSON backup files.
* **Path Provider SDK** (`path_provider: ^2.1.5`): Resolves sandboxed file paths.
* **FL Chart SDK** (`fl_chart: ^1.2.0`): Renders history data charts.
* **Riverpod SDK** (`flutter_riverpod: ^2.5.1`): App state management.

### 3. Packages Sending Data Over the Internet
* `google_mobile_ads`: Sends requests to AdMob servers to request, load, and track ads.
* `google_fonts`: Sends requests to Google Fonts servers to download font files at runtime.

### 4. Google Fonts Bundle Status
Google Fonts are **downloaded at runtime** over the internet and cached locally.
* *Verification*: There is no custom font family or asset directory registered under the `fonts` section of [pubspec.yaml](file:///d:/Fresh%20Projects/Tasbih%20counter/pubspec.yaml#L91-L109).

### 5. Analytics SDK Existence
**No analytics SDK exists** in the application.
* *Verification*: [pubspec.yaml](file:///d:/Fresh%20Projects/Tasbih%20counter/pubspec.yaml) contains no dependencies on Firebase Analytics, Mixpanel, Amplitude, Segment, or other tracking utilities.

### 6. Firebase Existence
**Firebase does not exist** in the application.
* *Verification*: No Firebase dependencies are declared in [pubspec.yaml](file:///d:/Fresh%20Projects/Tasbih%20counter/pubspec.yaml), and no initialization calls exist in [main.dart](file:///d:/Fresh%20Projects/Tasbih%20counter/lib/main.dart).

### 7. Crashlytics Existence
**Firebase Crashlytics does not exist** in the application.
* *Verification*: No crash reporting packages (such as Sentry or Crashlytics) are configured in [pubspec.yaml](file:///d:/Fresh%20Projects/Tasbih%20counter/pubspec.yaml).

### 8. User Account Existence
**No user accounts exist**.
* *Verification*: The app is completely decentralized and operates locally without registering or authenticating user profiles.

### 9. Login Feature Existence
**No login feature exists**.
* *Verification*: There is no authentication UI, session manager, OAuth registration, or sign-in code in the repository.

### 10. Location Access Status
**Location services are not accessed**.
* *Verification*: There is no location-related permission or API (such as Geolocator or Location packages) in [pubspec.yaml](file:///d:/Fresh%20Projects/Tasbih%20counter/pubspec.yaml).

### 11. Contacts Access Status
**Contacts are not accessed**.
* *Verification*: No contact APIs or contact-permissions exist in the codebase.

### 12. File Access Status
**Files are accessed solely for user-initiated backups**.
* *Export Backup*: App generates a backup JSON file in the sandboxed temporary directory and shares it using the system share sheet [settings_screen.dart](file:///d:/Fresh%20Projects/Tasbih%20counter/lib/features/settings/presentation/settings_screen.dart#L620-L630) or prompts the user to save it locally via [settings_screen.dart](file:///d:/Fresh%20Projects/Tasbih%20counter/lib/features/settings/presentation/settings_screen.dart#L636-L640).
* *Import Backup*: App opens a document picker allowing the user to select a single `.json` backup file from local storage [settings_screen.dart](file:///d:/Fresh%20Projects/Tasbih%20counter/lib/features/settings/presentation/settings_screen.dart#L686-L690).
* *Verification*: File operations require explicit user interaction via system dialogue sheets and are not automated in the background.

### 13. Camera Usage Status
**The camera is not accessed**.
* *Verification*: No camera packages or camera integration code exists.

### 14. Microphone Usage Status
**The microphone is not accessed**.
* *Verification*: No audio recording or microphone packages are integrated.

### 15. Notification Status
**Push and local notifications do not exist**.
* *Verification*: There are no notification manager plugins or notification channel setup configurations in [pubspec.yaml](file:///d:/Fresh%20Projects/Tasbih%20counter/pubspec.yaml) or [MainActivity.kt](file:///d:/Fresh%20Projects/Tasbih%20counter/android/app/src/main/kotlin/com/mkdevstudio/misbaha/MainActivity.kt).

### 16. Advertising Status
**Google AdMob advertisements exist**.
* *Banners*: Displayed on various screens using `AdaptiveBannerAdWidget` defined in [ad_manager.dart](file:///d:/Fresh%20Projects/Tasbih%20counter/lib/core/utils/ad_manager.dart#L195-L266).
* *Interstitials*: Loaded and shown between count sessions, subject to a 5-minute cooldown timer, inside [ad_manager.dart](file:///d:/Fresh%20Projects/Tasbih%20counter/lib/core/utils/ad_manager.dart#L45-L116).
* *Rewarded Videos*: Shown to unlock unlimited custom zikr slots inside [ad_manager.dart](file:///d:/Fresh%20Projects/Tasbih%20counter/lib/core/utils/ad_manager.dart#L118-L191).

### 17. Locally Stored Data
All data is stored locally in Android's sandboxed XML SharedPreferences format. Stored variables verified in [preferences_manager.dart](file:///d:/Fresh%20Projects/Tasbih%20counter/lib/core/utils/preferences_manager.dart#L18-L35) are:
* `active_counter` (Integer): The current active session count.
* `selected_zikr_id` (String): The ID of the currently selected prayer.
* `active_target` (Integer): Target limit for the counter.
* `active_rounds` (Integer): Total rounds completed.
* `theme_mode` (String): Theme layout choice (light/dark/system).
* `sound_enabled` (Boolean): Audio sound effects toggle.
* `haptic_enabled` (Boolean): Vibration feedback toggle.
* `font_size_factor` (Double): UI text scaling factor.
* `click_sound_type` (String): Selected sound variant for counter taps.
* `completion_sound_type` (String): Selected completion sound effect.
* `vocal_speed` (Double): Playback rate for vocal sounds.
* `counter_style` (String): Home screen counter layout design.
* `app_language` (String): Selected application localization language.
* `counter_display_arabic` (Boolean): Option to display zikrs in Arabic.
* `custom_zikrs` (String): JSON encoded user-defined custom zikr prayers.
* `unlocked_unlimited_slots` (Boolean): Store status for rewarded ad unlocks.
* `daily_streak` (Integer): Active daily streak counter.
* `last_active_date` (String): Timestamp of the last counter interaction.
* `zikr_history` (String): JSON encoded prayer count logs over time.

### 18. Data Leaving the Device
* **Zikr & Session Data**: **None**. All zikr logs, streaks, target values, history charts, settings, and custom lists remain local.
* **Device & Tracking Identifiers**: **Yes**. The Google Mobile Ads SDK transmits the Android Advertising ID, device hardware model, IP address, and interaction metrics to AdMob servers.

### 19. Backend Server Existence
**No custom backend server exists**.
* *Verification*: No network API clients, database connection endpoints, or remote hosts are configured in the code.

### 20. API Calls
**No API calls are made by the application code**.
* *Verification*: There is no dependency on `http` or `dio` packages in [pubspec.yaml](file:///d:/Fresh%20Projects/Tasbih%20counter/pubspec.yaml), and no custom network requests are executed.
