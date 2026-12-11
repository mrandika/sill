**Upstream's main merged into this fork's develop (2026-12-11, branch `develop`, main at 7327a7a7: upstream's 0.7.1).**
Local `main` fast-forwarded to `upstream/main` (1,034 commits since 52dbbdeb), then merged into `develop` with one
merge commit. 42 files conflicted. Each clash was decided with the fork's owner before it was resolved:
- The wire: upstream holds 45 for the Apple Pencil (`pen`), 46 for the camera and 48 for the microphone. This fork's
  camera stays on 46 (`CameraMessage`, its own payloads); its microphone moves from 45 to 48 (`MicrophoneMessage`,
  still its own `MicrophoneFormat`/`MicrophonePackets`, not upstream's planned reuse of kind 43's shapes). Both are
  cases of `StreamMessageKind` now and are taken off upstream's list of held numbers. Not compatible with a host or
  device from before this merge: a microphone from the old build sends kind 45, which this host reads as a pen.
- Files: this fork's file drop (#188: kinds 34 and 35, `FileChunk`/`FileDrop` in Clipboard.swift, `FileDrops`,
  `SendFileRow`, `handleFileDrop`, `WindowList.fileDrop`) is gone; upstream's Files (kind 49 with 34, FileHub,
  docs/files-plan.md) does it, a drop at a point on the picture included.
- The pinch: this fork's `magnify`/`MagnifyPhase`/`WindowList.magnify` and its Pinch Behavior row are gone; upstream
  merged the same work reworked (#261: `PinchPhase`, `.rotate`, `WindowList.pinch`, PinchRouting's Zoom on ‹Mac›).
- The sound: AAC-ELD stays at 256 kbps (d954ad6a; `AudioEncoder.bitrate`, now in `Sources/SillAudio`).
  `AudioPipeline` keeps both retries: this fork's quick ones (0.5, 1, 2, 4, 8, 15 s; `quickRetryTask`) and
  upstream's `AudioSourceRule` one (issue #365) after them.
- Immersive is now part of Full Screen. Upstream's Full Screen (PR #360, docs/full-screen-plan.md) hides the
  controls on every device, so this fork's Immersive mode (ImmersivePolicy, its bar, the top edge's swipe,
  ⌃⌥⌘B, Exit, `immersiveChrome`, `Tests/checks/immersive`) is gone. Its setting stays under the same key
  (`Sill.immersive`) as This iPad's "Desktop at This iPad's Size": while Full Screen hides the controls on an iPad
  and the Desktop streams (or nothing yet), the viewport carries `deviceDesktop` and the Mac makes the Device
  Desktop. The Mac's "Mirror other displays during Desktop at iPad's size" is the old Immersive mirror switch.
- The Device Desktop's display (DeviceDesktop.swift) had upstream's Virtual Desktop's IDs (vendor 0x5111,
  product 0x0002), which upstream takes as the Virtual Desktop's display (`DesktopDisplays.role`'s
  `.sillDesktop`, the Desktop's last stop). It has its own product now, `DesktopDisplays.deviceDesktopProduct`
  (0x0003), read as the stage's: a Sill display that is never a stop. macOS remembers it afresh.
- Display sleep: this fork's placeholder while the Mac's display sleeps (`displayMayStream`, PlaceholderInfo, the
  fade, the screens' sleep and wake observers) stays, judged with upstream's `lockAllowed`; a capture that stops
  goes through upstream's `captureStopped` unless the display is asleep. This fork's own wake on connect
  (`declareUserActivity`) is gone: upstream's DisplayWake declares it.
- The cursor's shape: polled off the main thread (this fork) and judged standard or the app's own (upstream's
  CursorClass, kind 50) on the main thread as it hands over.
- Kept from this fork beside upstream's: the two-finger tap as a right click (upstream's long press, Hold, Then Drag,
  stays as it is), Left Option as Command, Control + Swipe on Trackpad, Reverse Trackpad Scrolling, Face ID and
  Touch ID unlock, the microphone and camera switches, typing by the Mac's layout's keys (`LayoutKeys`, inside
  upstream's `TypedText` steps), Device-Only Sound's tap, the capture held to the panel's pixels.
- The Xcode project: this fork's `UnlockPolicy.swift` had the IDs upstream gave `VersionLabel.swift`; it is
  AE03/FE03 now. The bundle ID stays this fork's, the version upstream's 0.7.1.
- CLAUDE.md and the checks' README were moved with `Scripts/migrate-notes.py`: this fork's Current step entry is
  docs/steps/2026-10-30-develop.md, `unlock-policy`'s row its folder's README.md.
- Also from the checks: Packaging/Info.plist named NSAudioCaptureUsageDescription twice (this fork's Device-Only
  Sound and upstream's darkening): one string now says both (repo-rules). DeviceDesktop still makes its own display,
  outside SillDisplays and #380's guard (DisplayMakeGuard); `sill-displays` lists it as known. Moving it into
  SillDisplays as a role of its own is left to do.
- Verified: `swift build`; `Tests/checks/run-all.sh`, every check (six failed on the first run, each from the merge's
  numbering or the points above, and passed after); the iOS sources typechecked with
  `swiftc` against the iOS simulator SDK, with and without DEBUG. Not run: `xcodebuild` (Xcode's DerivedData is set
  to `/Volumes/Xcode`, not mounted here), the touch rig, any device.
- **Untested, on devices:** the microphone and camera on 48 and 46 with both new builds; Desktop at This iPad's Size
  in Full Screen (swipe the controls away with the Desktop streaming: Sill.log "Streaming the device's own desktop",
  back with the controls); the Virtual Desktop and the Device Desktop each still streaming its own display; the
  placeholder when the Mac's display sleeps; two-finger tap beside Hold, Then Drag.
