# GTRV iOS TestFlight — Continuity & Build Log

**Last Updated:** 2026-12-25  
**Repository:** `https://github.com/grandtheftradio/GTRV`  
**Branch:** `TestFlight`  
**Local Clone:** `C:\2TBSSD\CODE\GTR\GrandTheftRadioV\iOS\GTRV-TestFlight`  
**Scratch Copy:** `C:\Users\jrobbin\.gemini\antigravity\scratch\GTRV`

---

## 1. Objective & App Configuration

Configure the GTRV iOS app for **TestFlight** distribution via **GitHub Actions** (`Deploy to TestFlight`), loading audio and image assets dynamically from a user-selected device folder or the app's Files app Documents directory instead of bundling all media inside the app binary.

- **Xcode Project:** `GTRV.xcodeproj` (repo root)
- **Scheme / Target:** `GTRV`
- **Bundle Identifier:** `com.jaredrobbins.GTA-V-Radio`
- **Apple Development Team ID:** `387VNX25DJ`
- **iOS Deployment Target:** `16.2`
- **Info.plist:** `GTRV/Info.plist` (`UIBackgroundModes: [audio]`, `UIFileSharingEnabled: true`, `LSSupportsOpeningDocumentsInPlace: true`, `ITSAppUsesNonExemptEncryption: false`)

---

## 2. Key Architecture & Code Changes

1. **Dynamic Asset Loading (`GTRV/Logic/AssetManager.swift`, `GTRV/Logic/AudioPath.swift`, `GTRV/View/Settings.swift`):**
   - `AssetManager.shared` manages security-scoped bookmarks for a user-selected folder (`selectedFolderURL`), falling back to the app's Documents directory (`Files App -> On My iPhone/GTRV`) and then `Bundle.main`.
   - `Settings.swift` provides UI (`Select Folder` / `Change Folder` / `Reset`) using `.fileImporter(..., allowedContentTypes: [.folder])`.
   - `BackgroundImage.swift`, `ButtonImage.swift`, and `AudioPlayerDelegate.swift` load images via `AssetManager.shared.loadImage(named:)`.

2. **Swift Type & Compilation Fixes (Commits `95c92e0`, `788fe87`, `1d91915`):**
   - Registered `Plays.swift`, `Root.swift`, `StationID.swift`, and `CheckTime.swift` in `GTRV.xcodeproj/project.pbxproj`.
   - Made `Plays`, `Root`, and `StationID` `public` with explicit `public init(...)` initializers.
   - Kept `RadioStation.stationID: [StationID]?` as stored property (matching `RadioStations.swift`) and exposed computed `public var identity: [StationID]?` (`Identity` is `public typealias Identity = StationID`).
   - Updated `AudioPlayerDelegate.swift` to read `Station.root?.station ?? ""` instead of `Station.root ?? ""`.

3. **Xcode Project & CI Workflow Fixes (Commits `0975a3c`, `1dd5664`, and `macos-15` / UUID fix):**
   - Added missing `INFOPLIST_FILE = GTRV/Info.plist;` to the `Release` configuration in `GTRV.xcodeproj/project.pbxproj` (previously only set in `Debug` and accidentally dropped in `788fe87`).
   - Restored corrupted `PBXFileReference` UUIDs (`EBB3BEA7...` for `RadioStationButton.swift`, `EBB3BEA9...` for `Settings.swift`) in `GTRV.xcodeproj/project.pbxproj` that were broken in `788fe87` (caused `xcodebuild` exit code `74`).
   - Updated `.github/workflows/testflight.yml`:
     - Runner switched to `macos-15` (`macos-14` is no longer supported by GitHub Actions; `macos-26` hit arm64 capacity timeouts).
     - Logs installed `/Applications/Xcode*.app` and selects Xcode 26 (`Xcode_26.3.app` / `26.2` / `26.1.1`) falling back to `16.4` / `Xcode.app`.
     - Runs `xcrun agvtool` from repo root instead of `cd GTRV`.
     - Uses Python `base64.b64decode` instead of `base64 --decode -o`.
     - Sets `ExportOptions.plist` `method` to `app-store` and `provisioningProfiles` key to `com.jaredrobbins.GTA-V-Radio`.
     - Passes `CURRENT_PROJECT_VERSION="${{ github.run_number }}"` to `xcodebuild clean archive`.
     - Uploads `.ipa` artifact (`actions/upload-artifact@v4`) with `if: always()` before `xcrun altool --upload-app`.

---

## 3. GitHub Actions Run History

| Run # | Commit | Outcome | Notes |
|---|---|---|---|
| #1–#11 | up to `70d1221` | Failed | Steps 1–7 succeeded; Step 8 (`Build Archive`) failed with exit code 65 due to unregistered Swift files and `Root`/`StationID`/`Plays` mismatches. |
| #12–#13 | `95c92e0` .. `788fe87` | Failed | Step 8 (`Build Archive`) failed immediately with exit code 74 due to corrupted `RadioStationButton.swift`/`Settings.swift` `PBXFileReference` UUIDs introduced in `788fe87`. |
| #14 | `1d91915` | Failed | `macos-26` capacity timeout (`steps: []`, runner not acquired). |
| #15 | `1dd5664` | Cancelled | `macos-14` rejected immediately: `The configuration 'macos-14-arm64-us-default' is not supported`. |
| #16 | `277ba62` | Failed | `macos-15` booted in 63s; `pbxproj` valid; `Build Archive` failed with exit code 65. |
| #17 (Attempt 1) | `c1ccedc` | Failed | `AudioPlayerDelegate` fixed and `::error::` annotations enabled. `Build Archive` failed upfront in Xcode 26.3: `Signing certificate "Apple Distribution: Jared Robbins (387VNX25DJ)", serial number "130855D131FBF63F0164450030FC80A2", is not valid for code signing. It may have been revoked or expired.` |
| #17 (Attempt 3) | `c1ccedc` | Failed | `APP_STORE_CONNECT_API_KEY_ISSUER_ID` is now set; `Build Archive` & `Export IPA` succeeded, but `altool` failed with `(-39) AuthKey_***.p8 does not contain a valid authentication key`. Workflow updated to normalize/auto-decode `.p8` (raw PEM or Base64) and validate `BEGIN PRIVATE KEY` / `END PRIVATE KEY`. |
| #18 (Re-run) | `cc3a602` | **Success** | After updating `APP_STORE_CONNECT_API_KEY_KEY` with valid `.p8` PEM contents, Run #18 (`50183829852`) completed with `success` across all steps (`Build Archive`, `Export IPA`, `Upload IPA Artifact`, `Upload to TestFlight`). Build appeared in App Store Connect → TestFlight. |
| #19 (Pending) | `2359fb2` | Verified locally via Xcode | Fixed missing `Station.root?.song` prefix when resolving song paths in `AudioPlayerDelegate.swift`. Tested directly from Xcode on iPhone 17 Pro — audio playback and artist/title labels work as expected. Re-run #19 tonight when `macos-15` runner capacity is available. |

---

## 4. Current Status & Next Steps

- **Verified Working:** Folder-based images, audio playback, and artist/title labels all work on iPhone 17 Pro (verified via Xcode build of `2359fb2`).
- **Pending TestFlight Upload:** Re-run **Deploy to TestFlight** #19 tonight when GitHub `macos-15` runner capacity is available.
- **Upcoming Planned Work:**
  1. Update song titles and artist names for newer stations in `GTRV/Data/RadioStations.swift`.
  2. Redesign the main UI layout (`GTRV/View/Stations.swift`) to match the in-game radio wheel layout used in the web and Android versions.

---

## 4. Required GitHub Secrets & Certificates Checklist

Ensure these repository secrets are configured in GitHub (`Settings -> Secrets and variables -> Actions`):

- `BUILD_CERTIFICATE_BASE64` (from `C:\temp-certs\BUILD_CERTIFICATE_BASE64.txt`)
- `P12_PASSWORD` (stored locally in `C:\temp-certs\P12_PASSWORD.txt`)
- `BUILD_PROVISION_PROFILE_BASE64` (Base64-encoded App Store distribution `.mobileprovision` for `com.jaredrobbins.GTA-V-Radio`)
- `KEYCHAIN_PASSWORD` (temporary keychain password)
- `APP_STORE_CONNECT_API_KEY_KEY_ID`
- `APP_STORE_CONNECT_API_KEY_ISSUER_ID`
- `APP_STORE_CONNECT_API_KEY_KEY` (contents of `.p8` file)

---

## 5. How to Continue on Another Device

1. Clone or pull the `TestFlight` branch:
   ```bash
   git clone -b TestFlight https://github.com/grandtheftradio/GTRV.git
   ```
2. Check GitHub Actions (`https://github.com/grandtheftradio/GTRV/actions`) for the latest **Deploy to TestFlight** run.
3. If `Build Archive` or `Export IPA` fails, inspect the failed step logs on GitHub and share the compiler/signing error.
4. Once `Deploy to TestFlight` succeeds, install the build via the **TestFlight** iOS app and place your `Audio` and `Assets` folders either in `Files -> On My iPhone -> GTRV` or select a folder in the app's **Settings** screen.
