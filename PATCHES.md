# JUCE, patched (jhg)

Upstream JUCE with fixes for plug-ins hosted out of process (MainStage) and a few other bugs. One commit per fix, on a branch per JUCE version (`9.0.4-jhg`); releases are tags (`9.0.4-jhg.1`).

## Use it

```cmake
FetchContent_Declare (JUCE
    URL https://github.com/jacksongriggs/JUCE/archive/refs/tags/9.0.4-jhg.4.tar.gz
    DOWNLOAD_EXTRACT_TIMESTAMP ON)
FetchContent_MakeAvailable (JUCE)
```

A new fix means a new tag, so the URL changes and no cached copy goes stale.

## Fixes

| Fix | Where |
|---|---|
| Mouse events reach an out-of-process AU view; hover isn't lost moving between our windows | juce_NSViewComponentPeer_mac.mm |
| A submenu stays open in a host | juce_PopupMenu.cpp |
| macOS: a web cancel can't race the connection's destruction | juce_Network_mac.mm |
| The view answers `cursorUpdate:`; JUCE's cursor shows again after the window becomes key (two commits) | juce_NSViewComponentPeer_mac.mm |
| macOS: a web view loaded while hidden isn't loaded again when first shown | juce_WebBrowserComponent_mac.mm |
| `PopupMenu::Item::keepsMenuOpen`: an item with a tick keeps its menu open, and every tick is read again. The Mac's menu bar only: JUCE's own drawn menus still close | juce_PopupMenu.h, .cpp, juce_MainMenu_mac.mm |
| macOS: `createAudioIODeviceType_CoreAudio` takes a dispatcher, which runs what follows a change in the system's devices on the caller's thread. Without one it runs on the message thread, as before | juce_AudioIODeviceType.h, .cpp, juce_CoreAudio_mac.cpp |

Investigations are in Patch Change Control's `docs/bugs/`.

## A new JUCE version

Rebase the latest branch onto the new upstream tag as `<version>-jhg`, build a project against it, then tag `<version>-jhg.1`. JUCE's sources have CRLF lines: keep `core.autocrlf false` in this clone.
