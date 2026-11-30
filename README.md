# ECAE-Screen-Recorder
A free, ad-free native Android screen recorder featuring advanced audio capture, camera overlays, adaptive bitrate, privacy masks, recording recovery and offline video management. Developed by ECAE Game Studios.

ECAE Screen Recorder

QUANTUM CAPTURE — v1.1.0

Capture. Record. Create.

<p align="center">
  <img src="https://img.shields.io/badge/version-1.1.0-blue" alt="Version">
  <img src="https://img.shields.io/badge/platform-Android-green" alt="Platform">
  <img src="https://img.shields.io/badge/Android-10%2B-green" alt="Android">
  <img src="https://img.shields.io/badge/license-Freeware-blue" alt="License">
  <img src="https://img.shields.io/badge/price-100%25%20Free-brightgreen" alt="Price">
  <img src="https://img.shields.io/badge/advertisements-None-brightgreen" alt="Advertisements">
  <img src="https://img.shields.io/badge/privacy-Local%20Processing-blueviolet" alt="Privacy">
  <img src="https://img.shields.io/badge/edition-Quantum%20Capture-blueviolet" alt="Edition">
</p>

Developed by Edmundo Alemany (EdWorldAE)
Development Studio: ECAE Game Studios

Overview

ECAE Screen Recorder is a completely free native Android application designed to provide advanced screen recording, audio capture, video management and content creation capabilities directly on your mobile device.

Built around a modern AMOLED-inspired interface with neon visual elements, ECAE Screen Recorder combines customizable recording configurations with local processing, privacy-conscious functionality and advanced multimedia tools.

The Quantum Capture update introduces experimental recording recovery, adaptive encoding, privacy masks, recording bookmarks, audio diagnostics and nondestructive editing projects.

No advertisements. No subscriptions. No mandatory accounts. No internet permission required.

100% Free. No ads.

Core Features

Advanced Screen Recording

- Full-screen recording.
- Individual application window recording on Android 14 and newer.
- Custom region recording.
- Standalone camera recording.
- Camera picture-in-picture recording.
- Customizable recording resolution.
- Configurable frame rates.
- Hardware-supported video encoding.
- Adjustable recording quality.
- H.264 and MP4 recording configurations.
- Up to 4K output on compatible hardware.
- Portrait and landscape recording configurations.
- Pause, resume and stop controls.
- Frame capture during active recording.
- Android notification recording controls.

Available recording configurations depend on the capabilities of the device and its hardware encoders.

Audio Recording

- Internal system audio recording.
- Microphone recording.
- Combined system and microphone audio.
- Silent video recording.
- Digital audio processing.
- Per-source audio diagnostics.
- Mixed audio output.
- Audio extraction from existing recordings.

Internal audio capture is subject to Android restrictions and the permissions of the application being recorded.

Quantum Capture

Quantum Capture introduces an advanced collection of experimental and configurable recording technologies.

- Experimental checkpoint-based recording recovery.
- Recording segment indexing.
- Recovery journal management.
- Opt-in adaptive bitrate.
- Hardware encoder capability detection.
- Configurable keyframe intervals.
- Storage consumption estimation.
- Device capability diagnostics.
- Fixed privacy masks applied before video encoding.
- Recording structure inspection.
- Local recording quality reports.

Experimental checkpoint recovery is disabled by default.

Recording Recovery

The experimental recovery system is designed to improve the recoverability of recordings interrupted by unexpected application termination.

- Checkpoint-based recording segments.
- Persistent recovery indexes.
- Encoded sample and segment checks.
- Recovery journal updates.
- Reconstruction of compatible recording segments.
- Private staging of recordings.

Recovery is not guaranteed in every interruption scenario. Damaged or incompatible segments may prevent reconstruction, and the final unfinished segment may be lost.

Privacy Masks

Protect selected areas of your recording using configurable privacy masks.

- Fixed rectangular privacy regions.
- Masking before video encoding.
- Local processing.
- No cloud-based masking services.

Privacy masks are manually configured and do not automatically track moving objects or changing screen content.

Recording Library

Manage recorded content directly from the application.

- Browse saved recordings.
- Play recorded videos.
- Search recordings.
- Favorite recordings.
- Rename recordings.
- Share recordings.
- Export recordings.
- Trim supported video ranges.
- Create muted copies.
- Extract audio.
- Save individual video frames.
- Inspect recording information.
- Access recording bookmarks.

Nondestructive Editing

- Add bookmarks during recording.
- Add bookmarks during playback.
- Create nondestructive range projects.
- Export keyframe-aligned video ranges.
- Preserve original recordings during supported editing operations.
- Inspect recording structure locally.

Editing functionality is based on supported same-source MP4 remuxing and keyframe-aligned ranges. It is not a full multitrack or frame-accurate video editing suite.

Flexible Storage Management

- Save recordings to the default folder.
- Choose a custom save destination.
- Save recordings later.
- Configure automatic saving.
- Support Android document destinations.
- Retain privately staged recordings when saving fails or is cancelled.
- Estimate storage requirements before recording.

Default recording directory:

"Movies/ECAE Screen Recorder"

Interface and Personalization

ECAE Screen Recorder features a modern AMOLED-inspired interface designed around neon accents and customizable visual themes.

Six Available Themes

- Neon Violet
- Ocean Blue
- Emerald Pulse
- Solar Amber
- Crimson Shift
- Graphite Ice

Four Supported Languages

- English
- Spanish
- Simplified Chinese
- Hindi

Android-owned permission dialogs, notifications and system pickers retain their native system appearance and language.

Privacy and Security

ECAE Screen Recorder is designed around local operation and user-controlled recording.

- No internet permission required.
- No mandatory account registration.
- No advertisements.
- No cloud recording infrastructure required.
- Local recording and multimedia processing.
- Android screen capture consent respected.
- Camera and microphone permissions requested when required.
- User-controlled recording destinations.
- Configurable privacy masks.

The application does not bypass Android screen capture consent, protected content restrictions or digital rights management protections.

Users are responsible for obtaining the necessary permissions and consent before recording third-party content.

Technical Specifications

Specification| Details
Application| ECAE Screen Recorder
Version| 1.1.0
Release name| Quantum Capture
Version code| 10100
Platform| Android
Minimum Android version| Android 10
Minimum API level| 29
Target SDK| 35
Compile SDK| 35
Programming language| Java 17
Android Gradle Plugin| 8.7.3
Application ID| com.ecae.screenrecorder
Distribution| APK
Build status| Test-signed development build
License| Proprietary Freeware
Price| Free
Advertisements| None
Internet permission| Not required

Installation

1. Navigate to the Releases section of this GitHub repository.
2. Download "ECAE-ScreenRecorder-v1.1.0.apk".
3. Open the downloaded APK on your Android device.
4. Allow installation from the selected source if Android requests permission.
5. Complete the installation.
6. Launch ECAE Screen Recorder.

This version is distributed as a test-signed development build.

An APK signed with a different certificate cannot be installed as an update over an existing installation signed with the original certificate.

Getting Started

1. Select your preferred recording mode: Screen, Window, Region or Camera.
2. Configure the resolution, frame rate, recording quality and codec.
3. Select your preferred audio sources.
4. Tap Start Recording.
5. Approve the Android screen capture permission prompt.
6. Record your desired content.
7. Stop the recording using the application or notification controls.
8. Select your preferred save destination.
9. Access the saved video through the Recordings library.

For initial compatibility testing, the recommended configuration is:

- Resolution: 1080p
- Frame rate: 30 FPS
- Codec: H.264
- Container: MP4

Building From Source

The complete source distribution is provided for transparency and authorized inspection.

The application uses Java 17 and Android SDK 35.

Consult the included "BUILD-INSTRUCTIONS.md" for the supported compilation workflow, required tools and alternative build procedures.

The source distribution includes:

- Android application source code.
- Original application assets.
- Gradle configuration.
- Build scripts.
- Architecture documentation.
- Feature implementation matrix.
- Digital signal processing technical reference.
- Security audit documentation.
- Device compatibility documentation.
- Validation logs.
- Regression reports.
- Host-side tests.
- Known limitations.
- Development report.
- Proprietary freeware license.
- Third-party notices.

Source availability does not make this application open-source software. All usage remains subject to the license below.

Latest Release — v1.1.0

Quantum Capture

- Experimental checkpoint recording recovery.
- Opt-in hardware bitrate adaptation.
- Per-source audio diagnostics.
- Fixed privacy masks.
- Recording and playback bookmarks.
- Nondestructive range projects.
- Keyframe-aligned video exports.
- Local recording structure inspection.
- Storage estimation.
- Device capability diagnostics.

Development and Validation Status

This release has undergone host-side mathematical, rendering, audio-processing, recovery, adaptive encoding and editing logic validation.

However, Android runtime testing, emulator testing and physical-device validation have not been completed for v1.1.0.

Experimental features should not be relied upon for irreplaceable recordings until they have been validated on the intended device.

For additional information, consult:

- "TEST-REPORT.md"
- "KNOWN-LIMITATIONS.md"
- "FEATURE-IMPLEMENTATION-MATRIX.md"
- "DEVICE-COMPATIBILITY.md"
- "REGRESSION-REPORT.md"

Known Limitations

- Recording capabilities vary according to device hardware.
- Sustained 4K recording and thermal performance remain unverified.
- Experimental checkpoint recovery may lose unfinished recording segments.
- Audio synchronization has not been physically measured.
- Hardware encoders may ignore adaptive bitrate requests.
- Privacy masks do not automatically track moving content.
- Protected content may appear blank or unavailable.
- Video editing is limited to supported keyframe-aligned operations.
- Floating recording controls and instant replay are not included.
- Full multitrack audio and video editing are not included.
- Some technical diagnostics and legal documents remain in English.

---

ECAE Screen Recorder Proprietary Freeware License

Copyright © 2026 Edmundo Alemany (EdWorldAE). All rights reserved.

1. Permission to use

Subject to these terms, you may install and use ECAE Screen Recorder free of charge for personal and commercial screen recording. This is a license to use the software, not a transfer of ownership.

2. Ownership and restrictions

Ownership of the application, source code, branding, original assets and proprietary implementations remains with the respective copyright holder. Providing access to source code does not make this open-source software or expand the permissions in this license. Unauthorized redistribution, modification, resale, rebranding or sublicensing is prohibited except as expressly authorized by the applicable rights holder or permitted by applicable law.

3. Third-party components and recordings

Third-party components remain subject to their respective licenses. You retain ownership of the recordings you create, subject to applicable third-party rights. Nothing in this license grants permission to record, disclose or distribute content for which you lack the necessary rights or consent.

4. Disclaimer

To the extent permitted by applicable law, the software is provided as is, without express or implied warranties, including merchantability, fitness for a particular purpose and noninfringement. To the same extent, the copyright holder is not responsible for damages arising from use of the software. Nothing in this license limits rights or remedies that cannot lawfully be excluded.

---

Developer Information

Author: Edmundo Alemany (EdWorldAE)

Development Studio: ECAE Game Studios

Contact: edworldalemany44@gmail.com

License: Proprietary Freeware

Copyright: © 2026 Edmundo Alemany (EdWorldAE). All rights reserved.

---

Capture. Record. Create.

100% Free. No ads.

ECAE Game Studios
