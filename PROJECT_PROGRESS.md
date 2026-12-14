# AURA AI — Project Progress Report

## Milestone 1 Status: Completed & Preserved
- Native Kotlin + Jetpack Compose + Material 3 Android Gradle project (`applicationId = com.aistudio.auraai.k7m2vx`, minSdk 24, targetSdk 36).
- Custom cosmic adaptive launcher icon + bundled local typography (`Space Grotesk`, `Plus Jakarta Sans`, `JetBrains Mono`).
- True AMOLED cosmic interface (`CosmicBackground`, `AuraEnergyOrb`, `Reduced Motion`, `Battery Saver`).
- Android Keystore AES-256-GCM encrypted NVIDIA NIM API key vault (`AndroidKeystoreApiKeyStore`).
- Native Android Voice Pipeline (`AndroidSpeechRecognizerProvider`, `AndroidTextToSpeechProvider`, `AudioRouteController`).
- Jetpack Glance 1x1 Voice Widget (`AuraVoiceWidget`).

## Milestone 2 Status: Completed & Preserved
- Modular Device Action Engine (`DeviceActionManager`): flashlight, media volume/playback, battery & network telemetry, settings shortcuts, camera, gallery, file manager, alarms/timers, Maps navigation/search, reminders.
- Application Launcher (`AppLauncherManager`): natural-language aliases + Hindi/Telugu phrases + Play Store / web fallback.
- Smart Communication (`CommunicationManager`): `ContactsContract` disambiguation, WhatsApp/SMS/Email/Dialer drafting with mandatory user confirmation.
- Floating Assistant Orb (`FloatingOrbService`) & Quick Settings Tile (`AuraQuickSettingsTileService`).
- Multi-step AI Task Orchestration (`LocalCommandParser`, `AiTaskPlanner`, `TaskExecutionBanner`).

## Milestone 2.5 Status: Implemented & Repaired (Critical Stabilization)

### Root Causes Diagnosed & Fixed
1. **Main-Thread Network Crashes (`NetworkOnMainThreadException`)**:
   - Enforced `launch(Dispatchers.IO)` inside `callbackFlow` and `.flowOn(Dispatchers.IO)` on all OkHttp synchronous execute/SSE stream reading in `NvidiaApiClient.kt` alongside lifecycle-aware `ViewModel` state synchronization.
2. **NVIDIA API Key Desynchronization**:
   - Replaced unsynchronized reads with synchronous Keystore `.commit()` (`ApiKeyStore.kt`) and a single application-scoped `SecureCredentialRepository` (`LOADING`, `NOT_CONFIGURED`, `CONFIGURED`, `VERIFIED`, `INVALID`, `TEMPORARILY_UNAVAILABLE`), preventing race conditions on cold launch and distinguishing Keystore lock from missing key.
3. **NVIDIA Reasoning Model Token Exhaustion & Non-Chat Model Errors**:
   - Updated `testConnection` probe (`maxTokens = 256` + `chat_template_kwargs={"thinking": false}` with single HTTP-400 retry without extra field + fallback to `selectReliableProbeModel`).
   - Separated `delta.reasoning_content` / `message.reasoning_content` from final `content` and filtered non-chat models (`embed`, `rerank`, `guard`, `shield`, `reward`, `ocr`, `asr`, `tts`) in `NvidiaModelCatalog`.
   - Added DataStore persistence for discovered chat models and 6-stage `ConnectionTestResult` diagnostics.
4. **Multilingual Speech & TTS Language/Voice Fixes**:
   - Separated independent `sttLanguageCode`, `responseLanguageCode`, `ttsLanguageCode`, `autoMatchLanguage`, and `perLanguageVoiceMap` in `UserPreferencesRepository`.
   - Fixed `AndroidTextToSpeechProvider.selectBestVoice` so an `en-IN` voice is never forced onto Hindi (`hi-IN`) or Telugu (`te-IN`) utterances; added `LanguageDetector` (Devanagari, Telugu, Hinglish, Tenglish), `checkLanguageStatus`, and `"Install Voice Data"` intent launcher.
   - Added Telugu & Hindi voice command phrases to `LocalCommandParser` (`"బ్రో, యూట్యూబ్ ఓపెన్ చేయి"`, `"యూట్యూब్ ఓపెన్ చేయి"` -> `"यूट्यूब खोलो"`, `"आज मेरा दिन प्लान करो"`).
5. **Ephemeral RAM-Only Notification Intelligence & Priority Triage**:
   - Upgraded Room `AuraDatabase` to v3 (`MIGRATION_2_3` drops `notification_records`, adds `day_plan_items` / `DayPlanDao`).
   - Replaced disk notification storage with `TransientNotificationRepository` (auto-expires after 6h, never written to DB or JSON exports).
   - Enforces Keyguard lock-screen suppression, DND (`NotificationManager`), Quiet Hours (10 PM–7 AM), `OperatingProtocol`, OTP/UPI/banking blocking, 5-level priority classification (`Urgent`, `Important`, `Normal`, `Promotional`, `Silent`), interactive Focus Prompts (`Read it`, `Remind later`, `Open`, `Ignore`, `Mute`), and explicit `allowAiNotificationSummaries` toggle.
6. **Plan My Day + Operating Protocols + Security Hardening**:
   - Built `DayPlannerManager` (reads `CalendarContract.Instances` when `READ_CALENDAR` granted, adds 15m travel buffer, supports NVIDIA NIM schedule JSON or conflict-free offline deterministic scheduling) + `PlanMyDayScreen`.
   - Added `OperatingProtocol` (`Personal`, `Focus`, `Silent`, `Study`, `Executive`, `Private`), `BiometricPrompt` app-launch lock gate (`SecurityPrivacyManager`), Emergency Pause kill-switch, Guided step-by-step handoff bar, and `AllToolsScreen`.
7. **UI / UX & Keyboard Fixes**:
   - Fixed `ChatScreen` keyboard IME spacing (`WindowInsets.isImeVisible` + `.imePadding()`) and hid `AuraFloatingNavBar` while typing.
   - Cleaned `ChatScreen` header (`OperatingProtocol` pill) and `VoiceCallScreen` (removed horizontal language chip clutter).
   - Fixed `SettingsScreen` button/chip clipping (`FlowRow`) and added 6-Stage System Diagnostics report.

### Tested & Verified (Build Environment)
- Pure JVM unit suite (`./gradlew :app:testDebugUnitTest --tests "com.example.AuraCoreUnitTest" --tests "com.example.ExampleUnitTest"`) covering credential sync, `Dispatchers.IO` networking, reasoning model fallback, non-chat model filtering, SSE streaming, multilingual `LanguageDetector` & `LocalCommandParser`, transient 5-level notification privacy, `DayPlannerManager` conflict avoidance, and `AiTaskPlanner` allowlist security.
- Full Android APK build (`compile_applet` + `./gradlew :app:assembleDebug`).

### Untested (Requires Physical OPPO K13 5G / ColorOS 16)
- Live hardware verification of Android Keystore after ColorOS reboot/biometric prompt, `SpeechRecognizer` Hindi/Telugu recognition accuracy, Google TTS Hindi/Telugu voice pack installation, live `https://integrate.api.nvidia.com/v1` connectivity with user's key, `CalendarContract` real events, and `NotificationListenerService` under ColorOS 16 background policies.

### Remaining (Milestones 3–4)
- **Milestone 3**: Intelligent India Shopping Agent (`ShoppingProvider`, multi-store comparison, explicit checkout confirmation).
- **Milestone 4**: Proactive WorkManager briefings, Camera & PDF chunking pipeline, expanded Glance widgets.
