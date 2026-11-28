# CleanSMS release history

## v0.9.0-alpha.2

Alpha historical source release. The original release linked below contains the APK for local device testing.

### Improvements

- Replaced the cyan envelope launcher icon with a cyan and teal speech-bubble design across adaptive and density-specific assets.
- Recorded the historical Android upgrade milestone at version code 20000 and added a regression test for the upgrade path.

### Source and Android build

- Corrected source tag for [v2.0.0-alpha.1](https://github.com/HussainQ/SMS-Cleaner-Tool/releases/tag/v2.0.0-alpha.1). The historical APK carries Android version `2.0.0-alpha.1` (code `20000`).
- [Compare with v0.9.0-alpha.1](https://github.com/HussainQ/SMS-Cleaner-Tool/compare/82649e4f7020e7fb66e40f74cf6fdeb3a5285260...5ae4a4814d35c317799cc48e2b37f380132eff6d).

## v0.9.0-alpha.1

Alpha historical source release. The original release linked below contains the APK for local device testing.

### Features

- Reorganized navigation into Messages, Cleanup, Vault, and Settings. Cleanup groups Scan, Review, and Rules.
- Added a setup and permissions sheet and persisted the dark-mode preference with Jetpack DataStore.

### Improvements

- Consolidated appearance, cloud backup, and app updates in Settings, moved contact filtering into a popup, and introduced a cyan envelope launcher icon.

### Source and Android build

- Corrected source tag for [v1.0.0-alpha.1](https://github.com/HussainQ/SMS-Cleaner-Tool/releases/tag/v1.0.0-alpha.1). The historical APK carries Android version `1.0.0-alpha.1` (code `10800`).
- [Compare with v0.8.0-pre.1](https://github.com/HussainQ/SMS-Cleaner-Tool/compare/13df31605b62541abed7cec7c0b034447afebed2...82649e4f7020e7fb66e40f74cf6fdeb3a5285260).

## v0.8.0-pre.1

Pre-alpha historical source release. The original release linked below contains the APK for local device testing.

### Features

- Added an in-progress indicator while the scanner reads messages and evaluates rules.

### Performance and reliability

- Enabled R8 code and resource shrinking for release builds and replaced heavier icons with local vectors.
- Reduced classifier and contact-filtering overhead, and moved GitHub release fetching to OkHttp with clearer handling of API errors.

### Source and Android build

- Corrected source tag for [v1.7.3-pre.1](https://github.com/HussainQ/SMS-Cleaner-Tool/releases/tag/v1.7.3-pre.1). The historical APK carries Android version `1.7.3-pre.1` (code `10703`).
- [Compare with v0.7.0-pre.1](https://github.com/HussainQ/SMS-Cleaner-Tool/compare/53e6c50d8967cf37279fe384e3d819620c0d1c90...13df31605b62541abed7cec7c0b034447afebed2).

## v0.7.0-pre.1

Pre-alpha historical source release. The original release linked below contains the APK for local device testing.

### Features

- Added the Device Material UI setting, with system light and dark themes and Material You colors on supported Android versions.

### Improvements

- Applied the selected palette across screens, dialogs, and system bars, with fallback colors on older Android versions.

### Source and Android build

- Corrected source tag for [v1.7.2-pre.1](https://github.com/HussainQ/SMS-Cleaner-Tool/releases/tag/v1.7.2-pre.1). The historical APK carries Android version `1.7.2-pre.1` (code `10702`).
- [Compare with v0.6.0-pre.1](https://github.com/HussainQ/SMS-Cleaner-Tool/compare/badd0cc078628e90d9428b00f341f075dc40168a...53e6c50d8967cf37279fe384e3d819620c0d1c90).

## v0.6.0-pre.1

Pre-alpha historical source release. The original release linked below contains the APK for local device testing.

### Features

- Added Archived and Spam folder state for conversation threads and synchronized available folder metadata from system providers.

### Storage

- Persisted thread folder state locally in Room schema version 6.

### Source and Android build

- Corrected source tag for [v1.7.1-pre.1](https://github.com/HussainQ/SMS-Cleaner-Tool/releases/tag/v1.7.1-pre.1). The historical APK carries Android version `1.7.1-pre.1` (code `10701`).
- [Compare with v0.5.0-pre.1](https://github.com/HussainQ/SMS-Cleaner-Tool/compare/45f247a77d80ad230433cefb2a2a767d8dd7ae71...badd0cc078628e90d9428b00f341f075dc40168a).

## v0.5.0-pre.1

Pre-alpha historical source release. The original release linked below contains the APK for local device testing.

### Features

- Added SMS and MMS delivery handling, incoming-message notifications, and message sending through the repository.
- Extended message records to represent MMS and attachments.

### Improvements

- Updated activity launch behavior for opening the app from notifications.

### Source and Android build

- Corrected source tag for [v1.7.0-pre.1](https://github.com/HussainQ/SMS-Cleaner-Tool/releases/tag/v1.7.0-pre.1). The historical APK carries Android version `1.7.0-pre.1` (code `10700`).
- [Compare with v0.4.0-pre.1](https://github.com/HussainQ/SMS-Cleaner-Tool/compare/bb0c264646b9a2d0a76e05843f5d3994f9c867dc...45f247a77d80ad230433cefb2a2a767d8dd7ae71).

## v0.4.0-pre.1

Pre-alpha historical source release. The original release linked below contains the APK for local device testing.

### Features

- Added in-app APK installation and cached inbox data for contact-based filtering.
- Added a Recently Deleted view with a countdown and automatic removal of recovery snapshots after 30 days.

### Fixes

- Synchronized contact selection with background message updates to prevent stale selections from replacing the user’s choices.

### Source and Android build

- Corrected source tag for [v1.6.2-pre.1](https://github.com/HussainQ/SMS-Cleaner-Tool/releases/tag/v1.6.2-pre.1). The historical APK carries Android version `1.6.2-pre.1` (code `10602`).
- [Compare with v0.3.0-pre.1](https://github.com/HussainQ/SMS-Cleaner-Tool/compare/5e9903b4888088e6bfffcc1cb213827c439f721d...bb0c264646b9a2d0a76e05843f5d3994f9c867dc).

## v0.3.0-pre.1

Pre-alpha historical source release. The original release linked below contains the APK for local device testing.

### Features

- Added hierarchical Android Back navigation through dialogs, screens, and previously visited tabs.

### Fixes

- Made contact-scoped cleanup evaluate the active rules across the selected contacts’ full thread histories.

### Source and Android build

- Corrected source tag for [v1.6.1-pre.1](https://github.com/HussainQ/SMS-Cleaner-Tool/releases/tag/v1.6.1-pre.1). The historical APK carries Android version `1.6.1-pre.1` (code `10601`).
- [Compare with v0.2.0-pre.2](https://github.com/HussainQ/SMS-Cleaner-Tool/compare/08700ee443f697411b7009d7c235c66b878cc9fa...5e9903b4888088e6bfffcc1cb213827c439f721d).

## v0.2.0-pre.2

Pre-alpha historical source release. The original release linked below contains the APK for local device testing.

### Build and testing

- Updated CI to reuse the signing keystore across builds so Android can accept in-place installs when the package and signing certificate match.
- Added upgrade guidance for test devices with an older build signed with a different certificate.

### Source and Android build

- Corrected source tag for [v1.6.0-pre.2](https://github.com/HussainQ/SMS-Cleaner-Tool/releases/tag/v1.6.0-pre.2). The historical APK carries Android version `1.6.0-pre.2` (code `10601`).
- [Compare with v0.2.0-pre.1](https://github.com/HussainQ/SMS-Cleaner-Tool/compare/e269f6092a6515ec96f6126c95cb8cc090161d32...08700ee443f697411b7009d7c235c66b878cc9fa).

## v0.2.0-pre.1

Pre-alpha historical source release. The original release linked below contains the APK for local device testing.

### Features

- Added contact-aware cleanup rules, including targeting selected contacts and protecting VIP contacts.
- Added editable custom rules, a test recovery option for deleted messages, and an in-app update checker.
- Improved how CleanSMS takes and hands back the default SMS role.

### Performance

- Moved message processing off the main thread and reduced per-message work during classification.

### Source and Android build

- Corrected source tag for [v1.6.0-pre.1](https://github.com/HussainQ/SMS-Cleaner-Tool/releases/tag/v1.6.0-pre.1). The historical APK carries Android version `1.6.0-pre.1` (code `10600`).
- [Compare with v0.1.0-pre.1](https://github.com/HussainQ/SMS-Cleaner-Tool/compare/d403ea2d1b56a06502dc3946345be7347d21ac46...e269f6092a6515ec96f6126c95cb8cc090161d32).

## v0.1.0-pre.1

Pre-alpha historical source release. The original release linked below contains the APK for local device testing.

### Features

- Introduced the local test build for message scanning, deduplication, review, quarantine, and custom cleanup rules.
- Added thread-aware duplicate handling, local OAuth credential management, and SMS permission controls.

### Build and testing

- Added prerelease packaging and documentation, switched CI to Java 21, and corrected launcher action alignment for right-to-left layouts.

### Source and Android build

- Corrected source tag for [v1.5.0-pre.1](https://github.com/HussainQ/SMS-Cleaner-Tool/releases/tag/v1.5.0-pre.1). The historical APK carries Android version `1.5.0-pre.1` (code `10500`).
- [Commits through this first published release](https://github.com/HussainQ/SMS-Cleaner-Tool/commits/d403ea2d1b56a06502dc3946345be7347d21ac46).
