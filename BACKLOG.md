# Backlog

Open items as of 2026-10-10. Nothing here blocks anything.

## Check by hand
- **Volta look (2026-11-19).** Violent now draws with the shared volta-native LookAndFeel and follows macOS
  light and dark. It was only syntax-checked on Linux, never built or looked at. Check `make dev` in both
  appearances, switch appearance with the window open (`ViolentUI::refreshColours` remaps colours views set
  explicitly), and check the muted module colours read well in light mode. The standalone window's own
  background still comes from JUCE's default LookAndFeel.
- **Real pointer.** The "controls drift from their click areas" fix (1f971e7) was verified by driving the
  real standalone window with synthetic events and comparing its pixels, not with a physical
  mouse/trackpad. Worth a manual try: add a few components, click the buttons below them.
- **Zoom on a narrow display.** At 150% the window is 1572px wide. On a display narrower than that the OS
  clamps the width; JUCE now adopts the real size (no more drift), but the rack is wider than the window, so
  its right edge should clip with no horizontal scrollbar (reasoned from the code, not observed - the
  1920/2560-wide displays available while fixing never hit it). Consider capping zoom to what fits.

## Build / tooling
- **JUCE 9.0.6 (2026-12-06).** `CMakeLists.txt` now pins JUCE 9.0.6 (was 8.0.15). No source changes were
  needed: the 9.x breaking changes (Drawable no longer a Component, SVG loading, message box result codes,
  `createNewPeer`) don't touch Violent or volta-native's `juce/` look. Built (Standalone, VST3, tests) and
  launched on Linux only; the AU and the Mac build weren't built in that session. An older local `build/` may
  still be configured with `-DFETCHCONTENT_SOURCE_DIR_JUCE=build/_deps/juce-src`, which ignores `GIT_TAG`
  and keeps building 8.0.15: with network, run `rm -rf build && make dev` once to pick up 9.0.6.
- **Tests that fail regardless of JUCE.** "An Envelope Modulator attacks on note-on..." test 1, and "Every
  ConstrainedKnobSlider's clamped drag margin..." (it expects `setMouseDragSensitivity`, which the knob
  rework in 5faf494 dropped in favour of its own drag maths) fail on Linux. The real-click rack tests
  ("Cursor click routing ... real click on + Add Synth") also fail under a headless Linux X server, where
  8.0.15 crashed before reaching them; check them with `make test` on a Mac.
- **`ViolentTests` build warning.** `JUCE_STANDALONE_APPLICATION` is defined twice for that target (`=1` by
  `juce_add_console_app`, `=JucePlugin_Build_Standalone` inherited from the plugin target): 'macro redefined'
  warnings from JUCE's own CMake helpers. Harmless; left alone.
