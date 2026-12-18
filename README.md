# Trailer Park Racing (iOS)

SwiftUI shell that loads the bundled `Resources/index.html` game full-screen in a
WKWebView, fully offline. Display name: Trailer Park Racing.
Bundle ID: `com.trailerparkracing.app`. Version 1.1 (build 3), portrait only.

The game keeps its own on-phone save inside the app, separate from the
Trailer Park Racing Space — seasons/progress do not carry between the two.

## Building the IPA

Primary route: Codemagic (`codemagic.yaml`, workflow "Build unsigned IPA",
mac_mini_m2) builds an unsigned `TrailerParkRacing.ipa` (XcodeGen + xcodebuild,
signing disabled) for sideloading with iloader / SideStore / LiveContainer.
The GitHub Actions workflow (`.github/workflows/build-ipa.yml`) is the fallback
route and builds the same unsigned IPA on a macOS runner.

To update the game: replace `Resources/index.html` with the new standalone
game HTML, commit, and push, then start the Codemagic workflow.

## Professional finish

- App icon: Trailer Park Racing logo (1024px) on dark.
- True launch screen (`UILaunchScreen` in `project.yml`): dark
  `LaunchBackground` (#07090f) with the centered `LaunchLogo` (edge-feathered
  so it blends into the background), respecting safe area,
  followed by the Liquid Glass loading card while the game loads.
- Modern iOS look: Liquid Glass native shell (glass loading card, floating
  glass reload button, dark glass backdrop), deployment target iOS 26.0,
  runs on iOS 27. Glass APIs use availability checks with an
  ultraThinMaterial fallback.
- Dark interface style and light-content status bar throughout.

## Not included: home-screen widget

The Space's leaderboard widget is not in the IPA. A WidgetKit extension in an
unsigned, sideloaded IPA is not reliable: app extensions and the App Group
entitlement a widget needs to read the game's save are stripped or broken when
the IPA is re-signed for sideloading, so the widget would install broken or not
at all. Run-in-background is handled inside the game itself by wall-clock
catch-up instead.
