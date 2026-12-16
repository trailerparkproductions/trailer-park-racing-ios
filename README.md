# Trailer Park Racing (iOS)

SwiftUI shell that loads the bundled `Resources/index.html` game full-screen in a
WKWebView, fully offline. Display name: Trailer Park Racing.
Bundle ID: `com.trailerparkracing.app`.

The GitHub Actions workflow builds an unsigned `TrailerParkRacing.ipa` on a
macOS runner (XcodeGen + xcodebuild, signing disabled) for sideloading with
iloader / SideStore / LiveContainer.

To update the game: replace `Resources/index.html` with the new standalone
game HTML, commit, and push — the workflow rebuilds the IPA.
