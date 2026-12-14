# AURA AI — Feature Inventory (Milestone 2.5)

## Implemented Features & Modules

### 1. Core AI & Credential Vault
- **Encrypted Key Vault** (`core/security/ApiKeyStore.kt`, `SecureCredentialRepository.kt`): AES-256-GCM hardware-backed Keystore encryption, synchronous `.commit()`, unified `CredentialSnapshot` (`LOADING`, `NOT_CONFIGURED`, `CONFIGURED`, `VERIFIED`, `INVALID`, `TEMPORARILY_UNAVAILABLE`).
- **NVIDIA NIM Client** (`ai/nvidia/NvidiaApiClient.kt`, `NvidiaModels.kt`): Coroutine `Dispatchers.IO` enforced on all OkHttp calls, `/v1/models` chat-model discovery (excludes embeddings/rerankers/guard models), DataStore model caching, 6-stage `ConnectionTestResult` probe (`Network`, `Auth`, `Catalog`, `Model`, `Chat`, `Streaming`), `reasoning_content` separation, 16-token exhaustion fix + automatic probe fallback, SSE streaming with non-streaming fallback.
- **Operating Protocols & Modes** (`core/policy/AssistantBehaviorPolicy.kt`): `Personal`, `Focus`, `Silent`, `Study`, `Executive`, `Private` + AI modes (`Auto`, `Fast`, `Balanced`, `Deep Thinking`, `Voice`, `Agent Mode`).

### 2. Multilingual Voice & Speech
- **Independent Language Controls** (`core/preferences/UserPreferencesRepository.kt`, `voice/SpeechContracts.kt`): Separate `sttLanguageCode`, `responseLanguageCode`, `ttsLanguageCode`, `autoMatchLanguage`, and per-language voice selection (`perLanguageVoiceMap`).
- **Language Detector** (`LanguageDetector`): Detects Devanagari (`hi-IN`), Telugu (`te-IN`), Hinglish, Tenglish, and English.
- **Native TTS & STT** (`voice/AndroidTextToSpeechProvider.kt`, `AndroidSpeechRecognizerProvider.kt`, `AudioRouteController.kt`): Locale-safe voice matching, voice preview with language-appropriate sample sentences, missing voice pack detection + Android `ACTION_INSTALL_TTS_DATA` launcher, Speaker/Earpiece/Bluetooth audio routing.

### 3. Android Device Control & Task Execution
- **Device Controls** (`tools/DeviceActionManager.kt`): Flashlight, media volume & playback, battery & connectivity telemetry, system settings panels, camera, gallery, file manager, alarms, timers, Google Maps navigation & search.
- **App Launcher** (`tools/AppLauncherManager.kt`): Installed app discovery, English/Hindi/Telugu aliases (`"యూట్యూబ్ ఓపెన్ చేయి"`, `"यूट्यूब खोलो"`, `"open Blinkit"`), YouTube & Google deep links, Play Store & web fallbacks.
- **Smart Communication** (`tools/CommunicationManager.kt`): Contact search with `READ_CONTACTS`, duplicate contact disambiguation, WhatsApp/SMS/Email/Dialer drafting with mandatory explicit confirmation.
- **Plan My Day** (`agent/DayPlannerManager.kt`, `ui/screens/PlanMyDayScreen.kt`): `READ_CALENDAR` event anchoring + 15m travel buffers, NVIDIA NIM JSON planning + offline deterministic conflict-free schedule, custom time blocks persisted in Room (`DayPlanItemEntity` v3).
- **All Tools Hub** (`ui/screens/AllToolsScreen.kt`): Searchable categorized launcher for all device, communication, productivity, and diagnostic features.

### 4. Security, Privacy & Ephemeral Notifications
- **Ephemeral Notification Intelligence** (`notifications/TransientNotificationRepository.kt`, `NotificationPrivacyFilter.kt`, `AuraNotificationListenerService.kt`): RAM-only storage (never persisted in Room or exported), Keyguard lock/DND/Quiet-Hours awareness, OTP/UPI/banking/authenticator exclusion, 5-level priority classification (`Urgent`, `Important`, `Normal`, `Promotional`, `Silent`), interactive Focus Prompts (`Read it`, `Remind later`, `Open`, `Ignore`, `Mute`), explicit `allowAiNotificationSummaries` toggle.
- **Biometric Gate & Emergency Pause** (`core/security/SecurityPrivacyManager.kt`): `BiometricPrompt` / device PIN unlock screen on launch when enabled, 1-tap Emergency Pause pausing device tools & alerts.
- **System Diagnostics** (`SettingsScreen` / `AuraViewModel.runSystemDiagnostics`): Real 6-stage NVIDIA NIM probe + STT/TTS/voice-pack/permissions/network health report.

## Intentionally Deferred (Not Implemented in Milestone 2.5)
- **Milestone 3 Automated Shopping Checkout & Store Comparison**: Excluded by milestone scope; Home includes manual deep-link merchant search (`Blinkit`, `Zepto`, `Instamart`, `Amazon`, `Flipkart`, `BigBasket`) without fake orders or simulated transactions.
- **Milestone 4 Background Proactive Briefings & Multimodal PDF Chunking**: Scheduled for Milestone 4.
