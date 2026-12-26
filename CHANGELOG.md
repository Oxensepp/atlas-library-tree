# Changelog

## 1.2.0

- **Crash on exit fixed:** foobar2000 could crash when closing after Atlas had been used, seen with AMD graphics.
- **Languages:** German, French, Spanish and Simplified Chinese in addition to English. You can also add a translation of your own there. *Preferences → Media Library → Atlas Library Tree → Language*
- **Click only selects, if you like:** switch off *Click sends to the target playlist*. Enter, double-click and middle-click still send. *Right-click → Panel*
- **Folder for cache and reports:** keep them outside the profile, for example on another drive. *Preferences → Media Library → Atlas Library Tree*
- **Use for new panels:** the current columns, views and look become the default for panels you add. *Right-click → Presets*
- Upper and lower case no longer split entries: “Tool” and “TOOL” are one artist.
- Tracks of CUE sheets whose audio file is missing are no longer listed or counted.
- `%<album artist>%` uses the artist if there is no album artist, like `%album artist%`.
- No more extra “All” cover when there is only one album.
- The preferences open with the settings of the panel you come from.

## 1.1.0

- **Important fix:** dragging tracks from Atlas to a folder in Windows Explorer now copies the files. In 1.0.0 they were moved if the folder was on the same drive.
- **Show only what you need:** search field, filters, target playlist, view row and status line can be hidden one by one. *Right-click → Panel → Show*
- **Covers per row:** automatic or a fixed number, so that the covers grow with the panel. *Right-click → View*, or Ctrl + wheel
- **Follow playing track:** tree, covers and track list select the playing track, the maps fly to its artist. Off by default. *Right-click → Follow playing track*
- **More title formatting in your own views:**
  - `$nodisplay{…}` sorts by something without showing it.
  - `$swapbranchprefix{…}` shows “The Beatles” as “Beatles, The”, `$stripbranchprefix{…}` as “Beatles”.
  - `¦` puts several fields on the same level, for example `%<artist>%¦%<composer>%`.
  - Patterns with `|` inside `$if()`, or with `$puts()` and `$get()` across levels, work as in the Album List. A track with an empty result is hidden.
- Large covers are sharper.
- The report opens in your default browser.
- Fixed: the tree is there right away again when foobar2000 starts.
- Fixed: several `%<field>%` in one level now all create their own entries, not just the first one.
- Fixed: field names also work in capital letters, for example `%ALBUM%`.

## 1.0.0 — first release

- Tree, covers, track list and three maps of your whole collection (tiles, time map and a 3D music city).
- One, two or three linked columns in a single panel.
- Your own views, filters and sort order, picked from lists or typed as title formatting and queries.
- Like now playing, newest albums and tracks, autoplaylists from any filter, search or selection.
- Statistics report with charts and tables, with optional recommendations (off by default).
- 65 built-in presets, 24 color themes, fullscreen across one or several monitors.
- Default UI and Columns UI, 64 and 32 bit.
