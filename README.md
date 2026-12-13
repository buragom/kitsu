<h1 align="center">Kitsu - Anime Progress Tracker and Library Sync for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-ea580c?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><i>Kitsu - anime tracker, watch history, library sync, Windows desktop client</i></p>

<p align="center"><img src="./assets/cover.png" alt="Kitsu on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 One-Click Setup</h2>

<p align="center">
  <a href="https://buragom.github.io/kitsu/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Kitsu

Kitsu is a Windows desktop application for tracking anime you watch, organized around a personal watch history and synchronized with a self-hosted or hosted Kitsu library server. It is an open-source project published by the Kitsu team.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 1.5 GHz | Quad-core 2.5 GHz |
| RAM | 2 GB | 4 GB or more |
| Network | Internet connection for library sync | Broadband, stable connection |
| Storage | 150 MB free | 500 MB free |
| Library account | Kitsu account with server URL | Kitsu account with API token saved |

## Recipes

### Recipe 1: Add an anime to your watch list
Get a title queued so it appears in your library and counts toward progress.

1. Open the Search panel from the left sidebar.
2. Type the series name and press Enter to run the query.
3. Hover the matching result and click Add to Library.
4. Set the status to Planned or Watching in the dialog, then confirm.
​
**Gotcha:** Titles with multiple seasons appear as separate entries, so add each season you intend to watch.

### Recipe 2: Log episodes and sync progress
Record how far you have watched and push the count to your library server.

1. Select the series in your Library list.
2. Click the plus control next to the episode counter to advance it.
3. Repeat for each episode watched, or enter the count directly.
4. Open the Sync menu and choose Push Progress to send changes to the server.

**Gotcha:** Progress changes stay local until you push, so close the app only after a successful sync.

### Recipe 3: Import your existing history from a MyAnimeList export
Bring an older watch list into Kitsu without re-adding titles by hand.

1. Download your XML export from the previous tracker.
2. Open File, then Import, then choose the XML file type.
3. Select the exported file and pick a default status for unlisted entries.
4. Review the import preview and click Import to commit.

**Gotcha:** Episodes beyond a title's known total are clamped to the maximum count during import.

### Recipe 4: Fix a mismatched title after sync
Correct the wrong series when an automatic match grabbed a different entry.

1. Open the affected title from your Library list.
2. Click Edit and then Change Matching Entry.
3. Search for the correct title and select it from the results.
4. Confirm the replacement to move your progress to the right entry.

**Gotcha:** After rematching, push progress again or the local record and server entry stay out of step.

### Recipe 5: Connect to your own library server
Point the app at a self-hosted Kitsu instance instead of the default service.

1. Open Settings and select the Account tab.
2. Enter the server base URL in the Server Address field.
3. Paste your API token into the Token field.
4. Click Test Connection, then Save once it reports success.

**Gotcha:** A trailing slash or http versus https mismatch in the server URL causes the connection test to fail.

### Recipe 6: Back up your local library database
Keep a safe copy of your history before switching machines or reinstalling.

1. Open File and choose Export Library.
2. Pick JSON as the format and choose a destination folder.
3. Save the file and verify the size is non-zero.
4. Restore later through File, Import, and the saved JSON.

**Gotcha:** The export contains your watch history but not your server token, so keep the token stored separately.

## FAQ
​
### Can I track manga with Kitsu on Windows?
The desktop client focuses on anime entries. Manga tracking is handled through the Kitsu web library, not the Windows app.

### Does the app work offline?
Yes. You can log episodes and edit entries without a connection, then push progress to your library server once you are back online.

### Where does Kitsu store my local watch history?
Watch history and library data live in a local database inside the app's data folder under your Windows user profile.

### Can I run Kitsu against a self-hosted server?
Yes. Set the server address and API token in Settings, and the app syncs against that instance instead of the default service.
​
## Notes

Kitsu is an open-source project maintained by the Kitsu team. Windows is a trademark of Microsoft Corporation. This page is not affiliated with Microsoft or with any anime studio or distributor named in examples.

<!-- m:cf7d09e5ff -->
