# Trailer Park Racing (iOS)

SwiftUI shell that loads the bundled `Resources/index.html` game full-screen in a
WKWebView, fully offline. Display name: Trailer Park Racing.
Bundle ID: `com.trailerparkracing.app`.

The GitHub Actions workflow builds an unsigned `TrailerParkRacing.ipa` on a
macOS runner (XcodeGen + xcodebuild, signing disabled) for sideloading with
iloader / SideStore / LiveContainer.

To update the game: replace `Resources/index.html` with the new standalone
game HTML, commit, and push — the workflow rebuilds the IPA.

Modern iOS look: Liquid Glass native shell (glass loading card, floating glass
reload button, dark glass backdrop) built with the iOS 26 SDK on the macos-26
runner (Xcode 26.6) — deployment target iOS 26.0, runs on iOS 27. Glass APIs
use availability checks with an ultraThinMaterial fallback.
