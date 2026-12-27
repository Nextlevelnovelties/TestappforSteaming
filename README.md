# Next Level Live Studio — iPhone v1.0
Native SwiftUI Xcode project • Separate from the Next Level LED Backpack web app.

## Start here (Windows / Lenovo P53)
This ZIP contains editable source, not a signed IPA. You **cannot install a ZIP/Xcode project directly on iPhone**. Compilation and signing must happen on an Apple/macOS build machine. The project targets iOS 17 or newer and uses Xcode 26+ because the pinned HaishinKit SDK requires it.

### Option A — Codemagic + TestFlight (no Mac purchase)
1. Extract the ZIP on Windows. Create a **private** Git repository, and upload the contents of the NextLevelLiveStudio directory (including the .github directory, project, Sources and codemagic.yaml). The repo root must contain NextLevelLiveStudio.xcodeproj.
2. Enroll at https://developer.apple.com/programs/ if you don't already have an Apple Developer membership. Create an explicit App ID in Certificates, Identifiers & Profiles for `com.nextlevelnovelties.livestudio`. If unavailable, choose your own unique identifier and update it both in the Xcode project's PRODUCT_BUNDLE_IDENTIFIER (app and matching test bundle ID) and codemagic.yaml.
3. In https://appstoreconnect.apple.com/ create a new iOS app with that App ID, name, SKU and primary language. No public release is needed. Complete Apple's relevant agreements.
4. Connect your private repository to https://codemagic.io/ and add an App Store Connect API key integration named **Next Level App Store Connect** (or change the name in the YAML). Keep the .p8 key out of Git and never share it in chat. Configure an App Store distribution certificate/profile for the selected bundle ID in Codemagic's iOS signing settings; check their signing guide below. The supplied workflow expects those prerequisites.
5. First run the GitHub Actions workflow **Verify iOS source** (or have a Mac run the checks locally). It resolves the Swift package, compiles the app and tests, and runs the tests on an available simulator. This confirms compilation but does not test a physical camera or streaming.
6. When the checks pass, manually start the Codemagic **Next Level Live Studio - signed TestFlight build** workflow. It builds and uploads to your App Store Connect/TestFlight account only when invoked with your integration. For subsequent TestFlight uploads increment CURRENT_PROJECT_VERSION in the app target, because Apple requires unique build numbers.
7. Once processing completes, use App Store Connect → TestFlight → Internal Testing to add your own eligible user and install from the TestFlight app on your iPhone. Apple may request encryption/export compliance information. Beta builds expire; consult Apple's TestFlight rules.
8. Open the app and allow camera/microphone access. Follow the private test checklist below before a public stream.

Codemagic docs: https://docs.codemagic.io/code-signing-yaml/signing-ios/
Apple TestFlight: https://developer.apple.com/testflight/
HaishinKit 2.3.2: https://github.com/HaishinKit/HaishinKit.swift/tree/2.3.2

### Option B — Mac / Xcode
1. Open NextLevelLiveStudio.xcodeproj in Xcode 26 or later.
2. Let Xcode resolve the Swift packages (pinned to HaishinKit 2.3.2).
3. Select the **NextLevelLiveStudio** scheme, then select the app target → Signing & Capabilities. Select your own Apple team and a unique bundle identifier if needed.
4. Connect and trust your iPhone, enable Developer Mode if requested, select the real iPhone as the run destination, and press Run.
5. Run unit tests from Product → Test on an iOS simulator. For distribution, select Any iOS Device and Archive, then distribute via App Store Connect/TestFlight.

## Using the studio
- **Playlist:** The default site is the Netlify address referenced in the provided backpack deployment. Verify it is your current site, then press **Import backpack playlist**. The app calls GET /api/cloud-settings?display_id=main-display. It consumes only the supported display fields, stores the resulting local playlist and never POSTs to the backpack API. No Supabase service role key or Admin PIN is needed or included. A new import replaces the local playlist only, after confirmation. Import is manual, not a continuous mirror.
- **Studio:** Enable camera. Use front/rear switch, zoom, microphone mute, previous/next/pause, show/hide, sliders and drag handle. Dragging the outline positions the overlay; the outline and labels are **preview UI only**, not baked into the recording. Transparency 0% = opaque, 100% = invisible. Background transparency controls the solid background only. An opaque photo/video still covers camera pixels where the media itself is drawn. QR codes are fully opaque with a white quiet zone unless whole-overlay transparency is used. Larger/lower-transparency QR is easier to scan.
- **Output:** 9:16 or 16:9 at 720p or 1080p, target 30 fps. The app interface is portrait. The camera output is portrait-oriented and landscape mode crops its center; 1080p output can be upscaled depending on camera/crop. Set dimensions before going live. Keep the app foregrounded; backgrounding stops recording and streaming on purpose.
- **Record:** Record the composited video on your device without going live. Recordings tab lets you play, share (including Save to Files if available) or delete MP4 files. The app's Documents directory is exposed to Files. The mic is recorded when available; playback ads are deliberately silent on this first release. Auto-record can start a recording when you go live. End Stream and Stop Recording are independent.
- **Streaming tab:** Open Facebook Live Producer or YouTube Studio. Create an eligible live broadcast with streaming software, copy that platform's ingest URL **and stream key**, select destination, enter the values and save. Keychain holds stream keys on this device. The defaults may be replaced by your platform-provided server URL. Use secure RTMPS whenever possible. For simultaneous direct destinations, enable both. Use a private/test audience and confirm the public broadcast in each platform dashboard; 'Ingest connected' only indicates the RTMP publish call succeeded, not audience visibility. Keep the app foregrounded and keep screen on. Do not share your stream keys.
- **Custom content:** Add text, direct HTTPS image/MP4/MOV media cards, QR and price/disclosure; import an image or MP4/MOV from Files. Save local overlay layout presets. Reorder the playlist in Edit mode. Stream-key configuration is independent of the backpack. Use only content you are authorized to broadcast.
- A 720p stream at the configured ~2.5 Mbps video bitrate plus audio/protocol overhead needs a stable upload connection; two independent 720p streams need roughly twice the bandwidth. 1080p has higher bitrate and more thermal/battery demand. Start with one destination at 720p.

## What is implemented vs not implemented
Native v1 is a source implementation, not a verified App Store build. The existing backpack ZIP remains unchanged.

Implemented source:
- AVFoundation camera/microphone capture with native CI compositor, AVAssetWriter MP4 recording, shared composited frames to RTMP destinations using HaishinKit, bounded sample queues and capped reconnect attempt loop.
- Read-only cloud playlist import using actual uploaded deployment schema: `mediaItems`, `sponsorItems`, `fullAdItems`, `productItems`, `vendingProducts`, `enabledWidgets`, `widgetOrder`, duration and media-fit fields. Vending products appear as individual product cards linking to /shop/ instead of the full vending grid.
- Native 9:16 display card renderer, text, image, direct video, QR, custom actions, product disclosure and price. Advertisements are adapted to a native card, not pixel-for-pixel copies of the entire website.
- Local independent playlist, manual refresh, presets and saved destination choices. Skips inactive items, sold-out vending products and location-restricted content. Does not perform location tracking.
- No calls to paid-post playback heartbeats, instant-post marking endpoints, ordering endpoints or mutation endpoints. Does not consume paid advertising time or trigger physical backpack behavior.

Not included in this version:
- Exact website mirroring, browser/HTML widgets, live MTA/weather/scores, dynamic map/navigation, photo booth, music studio, paid ads, guest queues and other complex widgets. Unsupported categories are reported on import. URL-based YouTube/Vimeo/Drive embeds, SVG, WebM and other unsupported formats are skipped; animated GIF may be rendered as a still. Direct media video may require orientation/codec testing. Native layouts are not identical to all physical display layouts.
- Cloud remote control, automatic cloud refresh, server restreaming, automatic adaptive bitrate, public App Store submission or background broadcasting.
- No actual Apple account setup, signing, simulator build run, device installation, or streaming account authentication completed in the development environment. The code needs Xcode compilation and physical-device qualification before production use.

## Device test checklist (before public broadcast)
1. Confirm Xcode package resolution, unsigned build and all unit tests succeed. If the SDK's platform/build environment changes, resolve build issues before signing.
2. Install via Xcode/TestFlight. Start camera, allow mic, flip camera, test zoom and mute. Verify app handles permission denial gracefully.
3. Import from your own Netlify site. Confirm expected supported assets, ordering, duration, QR destination, sold-out filtering, price and disclosure. Check original backpack still plays unchanged.
4. Record a 30-second 720p portrait clip. Change whole transparency from 0→50→100%, position, size, background transparency, and pause/next during capture. Confirm playback contains the same composite and audio on/off, no outlines or buttons. Scan QR from an exported frame.
5. Record a landscape 720p clip; inspect crop and audio sync. Repeat for 1080p only after stable 720p.
6. Test one destination with a platform-created private or unlisted stream. Confirm actual decoded video, microphone audio and changing overlay on a second device. Verify Stop Live closes ingest and recording remains active until stopped.
7. Test reconnect by briefly disabling and restoring connectivity, and confirm each destination's actual dashboard state. Verify reconnection does not create duplicate public events.
8. Test simultaneous direct streaming to Facebook + YouTube, battery, thermal throttling and cellular upload. Test on moving cellular connection with a non-public broadcast before relying on it outside.
9. Test background/phone lock stopping and finalizing the local recording. Confirm no unintended broadcast resume on returning.
10. Check all platform rules for affiliate disclosures and your authorization to distribute media.

## Source map
- Models.swift / BackpackClient.swift: native card model, positions and source schema adapter.
- CardRenderer.swift: native design, QR encoding and video composition.
- CaptureEngine.swift / Recorder.swift: capture, frame fan-out, local H.264/AAC MP4.
- Broadcast.swift: configured direct RTMP(S) connections and reconnect attempts.
- StudioModel.swift / StudioView.swift: state, playlist, permissions, Studio interface and controls.
- Keychain.swift: stream-key storage.
- Tests/StudioTests.swift: synthetic import/filtering/QR, target and geometry checks.
