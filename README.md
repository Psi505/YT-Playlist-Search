<p align="center">
  <img src="https://github.com/Psi505/YT-Playlist-Search/blob/main/YT-Playlist-Search/icons/128x128.png?raw=true"/>
</p>


# YouTube Playlist Search Extension

A lightweight Chromium extension that adds a search bar to any YouTube playlist.

## Features

* Search any playlist, including Watch Later, by title
* Indexes the whole playlist, so every match is reachable, including videos you have not scrolled to
* Results show in a list that only draws the rows on screen, so huge playlists are no heavier than small ones
* Word order and accents do not matter (`piano concerto` matches *Concerto for Piano*)
* Index is cached for 6 hours
* No API keys. The only permission is `storage`
* Works in Chrome, Edge, Brave, and other Chromium browsers

## Demo

Searching 13Cubed's 119-video Digital Forensics playlist for `memory`. The index
covers the whole playlist, not just the 100 rows the page renders at first, and
each match keeps its place in the playlist (2, 9, 11, 17, ...).

![Searching a 119-video playlist for "memory" in dark mode](screenshots/demo-search.png)

## How it works

Indexing runs in the page's own JavaScript world. From there it can read YouTube's live settings and send requests as the page itself. That is what lets private playlists like Watch Later index fully.

Search does not hide rows in YouTube's list. YouTube keeps only a few hundred rows on the page at a time, so hiding rows could never reveal a match you have not scrolled to. Instead, matches come from the full index and are drawn into a list of their own.

## Repository Structure

```
YT-Playlist-Search/            # root folder
└── YT-Playlist-Search/        # extension files
    ├── icons/
    │   ├── 48x48.png
    │   └── 128x128.png
    ├── manifest.json
    ├── page_bridge.js         # runs in the page's world: indexing
    └── content_script.js      # runs in the extension's world: UI
```

## Installation

1. **Get the code**

   * **Clone with Git** (if you have Git):

     ```bash
     git clone https://github.com/Psi505/YT-Playlist-Search.git
     ```
   * **Or Download ZIP** (no Git needed):

     1. Go to the [YT-Playlist-Search](https://github.com/Psi505/YT-Playlist-Search) repo.
     2. Click **Code** → **Download ZIP** and extract it.

2. **Load the extension in your browser**

   * Open `chrome://extensions/` (or `edge://extensions/`, `brave://extensions/`).
   * Enable **Developer mode**.
   * Click **Load unpacked** and select the `YT-Playlist-Search/YT-Playlist-Search` folder.

Open YouTube and go to any playlist. The search box appears near the top of the list.

> **Tip:** Move the repo folder to a permanent location, such as an `Extensions` folder in your user profile, so you don't lose it when cleaning up your downloads.
