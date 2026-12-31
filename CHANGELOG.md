# Changelog

## 1.3.0

- **New ⋯ button at the top right** for everything about the panel: views, statistics, themes, presets and settings. A right-click on an entry is now about that entry, a right-click on an empty spot opens the same menu as the button. The button replaces `{ }`; the query is now under *Show query* in the filter menu.
- **Search history:** the arrow in the search field lists your last searches. Or press Alt + Down there.
- **Covers only:** a wall of covers without names and gaps. The tooltip shows the names. *⋯ → View → Covers only*
- **Own target playlist for a panel:** two Atlas panels can now fill two different playlists. *Click the playlist name at the top right → Only for this panel*
- **New playlist…** in the same menu creates a playlist and uses it as the target. The tooltip shows the full name.
- **Playlist as the source of a panel:** a click now selects the tracks in that playlist and a double-click plays them there, instead of copying them. Copying is still in the right-click menu.
- **Statistic “Sub-items”:** how many entries are directly below, for example albums per artist. *⋯ → Statistic*
- **Pattern help** in the dialog for your own views explains levels and the special functions, with examples.
- Filters sit next to the view name if there is room, so the list gets more space.
- Maps: if an artist also has tracks in other genres, the sign under the mouse says how many belong to the genre shown, for example “Progressive Rock: 1,259 of 1,286 tracks”.
- Covers added to a folder later show up on their own. Use *Reload covers* for covers you have replaced.
- Fixed: with *One playlist per view* and several columns, the button named the playlist of the first column instead of the last one, which is where the tracks go.

## 1.2.1

- **Faster start:** foobar2000 responds sooner after launch and the views are up to date earlier. Memory for the search is only used once you search.
- **Smoother scrolling**, above all in the cover view.
- **File sizes count each file once**, also with CUE sheets and SACD images. Before, a file was counted for every track in it.
- **Missing covers:** on request, foobar2000's stub image is shown there. *Right-click → View → Stub image of foobar2000 where a cover is missing*
- Maps: a genre with only a few artists is now part of its parent genre, or of “Other” if it has none. Before, it could end up in a genre that is merely related.
- Cover view: short marks next to the scroll bar instead of names that covered the albums on the right.
- User interface font is used with its weight and italics, not just its name and size.
- More texts are translated: the commands in the main menu, color themes, preferences pages and the About text. Scripts still call the commands by their English names. The Chinese translation was revised by Xyun.
- Columns UI: Atlas is listed in the same group as the built-in panels, also in translated versions.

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
