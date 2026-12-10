# Fomo Bingo mobile tester downloads

Public Android APK downloads for invited Fomo Bingo testers. Fomo Bingo was called Buzz Bingo until December 2026.

Canonical Android download page (use this link in guides and browser surfaces):

https://www.fomobingo.com/tester-guide/

GitHub release archive and fallback:

https://github.com/JanarDot/buzz-bingo-mobile-downloads/releases/latest/download/buzz-bingo-android-arm64.apk

Every published release must keep the asset filename `buzz-bingo-android-arm64.apk`, because the download page and older app versions fetch that name. The file is saved on the phone as `fomo-bingo-v<version>-android-arm64.apk`. The tester guide checks the APK against its published file size and SHA-256 before offering the save action.

This repository is public. Never add secrets, keys or private files here.

Changes go through a pull request. A merge does not publish the website; see the Fomo Bingo release runbook kept by the project owner.
