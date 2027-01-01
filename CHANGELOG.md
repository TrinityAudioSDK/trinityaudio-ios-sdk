# Change Log
This document contains release notes for the TrinityAudio iOS SDK

## 3.7.x
Released on Jan 04, 2027
- Forward the new GPP US National (v3) opt-out field `MspaOptOut` to the player

## 3.6.x
Released on Nov 20, 2026
- A consent change made while the TTS or Pulse player runs (TCF v2 / GPP / US Privacy) now applies without recreating the player — playback continues
- Added `updateConsent(settings:)` for apps that pass consent in `settings`

## 3.5.x
Released on Nov 20, 2026
- Minimum supported iOS version is now 15.0 (was 14.0)

## 3.4.x
Released on Sep 07, 2026
- Added support for chapters in the TTS player
- Added support for the SDK feature set, so the player shows only features the SDK supports

## 3.3.x
Released on Aug 05, 2026
- Forward CMP-stored consent to the player: TCF v2 (`IABTCF_*`), GPP (`IABGPP_*` incl. parsed section fields) and legacy `IABUSPrivacy_String`
- TCF v1 (`IABConsent_*`) keys are no longer read

## 3.2.x
Released on Nov 15, 2024
- Pulse player improvements
- Forward `getTimeUpdateData` event

## 3.1.X
Released on Oct 28, 2024
- xCode 16 compatibility - remove Bitcode

## 3.0.X
Released on Sep 24, 2024
- Support Pulse player

## 2.1.X
Released on Oct 1, 2024
- xCode 16 compatibility - remove Bitcode

## 2.0.X
Released on Nov 23, 2023
- Support for SwiftUI

## 1.0.X
Released on Sep 4, 2023
- Min supported iOS 14.x
- IDFA consent 
- SDK version reporting fix
- GDPR/USPrivacy support
- Darkmode support 

## 0.3.X
Released on May 8, 2022
- Renaming `TrinityAudioSDK` to `TrinityPlayer` for iOS 13.3 (SPM) support

## 0.2.X
Released on Sep 13, 2021
- External player pausing
- Player events listener
- iOS 10.x and up support

## 0.1.X
Released on Feb 22, 2021
- Initial SDK version 
- TTS player integration
- publish to cocoapods
- Swift package manager (SPM) support  
