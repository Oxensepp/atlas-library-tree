# Atlas Library Tree

A fast and easy to use library browser for [foobar2000](https://www.foobar2000.org). Tree, covers, track list and three
maps of your whole collection, in one panel.

The focus is on **performance**, also with very large libraries, and on **ease of use**. No scripting, no query language
needed (but still possible).

Windows · Default UI and Columns UI · 64 and 32 bit · light and dark\
English, German, French, Spanish, Simplified Chinese

**[Download the latest version](../../releases/latest)** · [Changelog](CHANGELOG.md) · [foobar2000 component page](https://www.foobar2000.org/components/view/foo_atlas)

<img src="screenshots/01-hero.png" width="860" alt="Atlas Library Tree in foobar2000">\
*139,330 tracks as a music city. A click on the Jazz district lists its albums on the right.*

## Highlights

- **Performance** – native C++, made for large libraries
- **One, two or three columns in a single panel** – no splitters or linking needed
- **Your own views** – pick the levels from a list or use title formatting
- **Editable filters** – combine them as chips or build your own
- **Editable sort order** – for albums and tracks, in all panels and in the playlist
- **Your library as a picture** – tiles, time map or a 3D music city
- **Statistics report** – charts and tables, with optional recommendations

## Layout

![One column and three columns](screenshots/02-columns.png)\
*Left: one column. Right: three columns, still a single panel.*

- **The three-dots button (⋯)** at the top right holds everything about the panel: views, statistics, themes, presets and
  settings. A right-click on an empty spot opens the same menu, a right-click on an entry is about that entry.
- **All in one panel:** ⋯ → *Panel* → *Single column*, *Two columns* or *Three columns*. The columns are already linked, each filters the next one. The dividers can be dragged.
- **The classic way:** put several Atlas panels anywhere in your layout and link them with *Panel → Source*. Linked
  panels act as one browser and share their look.
- **Any view in any column:** tree, covers, track list or map, switched with the four buttons at the top.
- A panel can also show the active playlist, a fixed playlist or the playback queue instead of the library. In a panel that
  shows a playlist, a click selects the tracks in that playlist and a double-click plays them there; nothing is copied.
- **As much or as little as you like:** *Panel → Show* hides the search field, filters, target playlist, view row and status
  line one by one. Everything stays available with a right-click.
- **Covers per row:** automatic, or a fixed number, so that the covers grow with the panel (⋯ → *View*).
- **Covers only:** a wall of covers without names and gaps; the tooltip shows the names (⋯ → *View*).
- **Missing covers** can show foobar2000's stub image (⋯ → *View*).
- On request all views follow the playing track: tree, covers and track list select it, the maps fly to its artist.

| Views | |
|---|---|
| Trees | Genre › Album Artist › Album, Album Artist › Album, Artist › Album, Year › Album, Decade › Year › Album, Folder |
| Lists | Genre, Album Artist, Artist, Album, Year, Decade |
| Track list | One row per track; click a header to sort, drag the lines to resize |
| Maps | Tiles, time map, city |
| Your own | Up to six levels from a list of fields or as title formatting, for example Genre › Composer › Album |

<img src="screenshots/14-covers-only.png" width="620" alt="Covers only">\
*Covers only: the album view without names and gaps.*

*New view…* in the view menu starts with the current view and shows how a track of yours is sorted in. Patterns from
other library viewers can be pasted, also those with `|` inside `$if()` or with `$puts()` and `$get()` across levels. If such
a pattern returns nothing for a track, the track is hidden. Some additions known from Library Tree work as well; *Pattern
help* in the dialog explains them all with examples:

- `$nodisplay{X}` sorts by X without showing it. Newest albums first:
  `$nodisplay{$sub(99999,%date%)}%album%`
- `$swapbranchprefix{%<artist>%}` shows “The Beatles” as “Beatles, The”, `$stripbranchprefix{%<artist>%}` as “Beatles”
- `%<artist>%¦%<composer>%` puts both on the same level: a track appears under each of its artists and composers

<img src="screenshots/13-new-view.png" width="500" alt="New view">\
*A view of your own with four levels. The preview shows where a track ends up.*

<img src="screenshots/04-track-list.png" width="700" alt="Track list">\
*Genre, album artist and a sortable track list.*

You can choose the number on the right of each row: tracks, albums, sub-items, duration, size, years, rating, play count,
last played, date added, dynamic range, BPM or any field of your own.

## Search and editable filters

<img src="screenshots/03-search.png" width="620" alt="Search with covers">\
*Search results as covers. Views, columns and maps all follow the search. The arrow in the search field lists earlier
searches.*

<img src="screenshots/05-filters.png" width="580" alt="Filters">\
*Filter menu, active filters as chips, and the filter editor with its live count.*

- **Chips:** Lossless, Hi-res, Never played, Added in the last 4 weeks, Rated 4 or more … Click to combine, click ✕ to
  remove.
- **Your own filters:** pick field, condition and value. Atlas suggests the values from your library and counts the
  matches as you go.
- **Like now playing:** same artist, album, genre, year or decade as the current track. Or drag tracks onto the filter
  bar.
- **Newest only:** the latest 100, 500 or 1000 albums or tracks, for the whole library or per genre.
- **For experts:** *Show query* in the filter menu shows the foobar2000 query behind the chips, ready to edit.
- *New autoplaylist* turns filters, search and selection into a playlist that foobar2000 keeps up to date.

## Editable sort order

<img src="screenshots/06-sort-order.png" width="380" alt="Sort order">

⋯ → *Sort albums by*: year, name or folder. *Edit sort order…* offers two fields each for albums and for the
tracks of an album, ascending or descending, from the list or as title formatting. Leading words such as “The” can be
ignored. The setting applies to all panels, and the playlist gets the same order.

## Your library as a picture

The maps show all artists of your library, arranged by genre. You can zoom, search, filter and click. They use only your
own tags and a built-in table of about 230 genres, no internet.

Every artist appears **once**, in the genre most of their tracks have, and counts there with all of their tracks. If some of
them have another genre, the sign under the mouse says so: “Frank Zappa · Progressive Rock: 1,259 of 1,286 tracks”.

<img src="screenshots/07-tiles.png" width="700" alt="Tiles">\
***Tiles:** every artist is a tile, related genres are neighbors. Frank Zappa is selected here.*

<img src="screenshots/08-time-map.png" width="700" alt="Time map">\
***Time map:** genres start around the time they emerged, artists appear with their first album in your library. Funk is selected
here.*

![Music city](screenshots/09-city.png)\
***Music city:** every artist is a building, every genre a district. Here the area shows the number of tracks and the
height the play count.*

The city is highly configurable:

- **Area and height** by any statistic: tracks, plays, rating, last played, date added, size …
- **Seven color schemes** for genres, among them *Mood of the music*, *Neon*, *Vintage* and *By era*.
- **Viewing angle:** turn and tilt it with the middle mouse button; it also leans gently with the mouse.
- **Motion:** buildings grow when you search or filter; on request the view flies to the playing artist or looks around
  slowly in fullscreen. All of it is optional.

F11 shows any view in fullscreen, across one or several monitors.

## Statistics report

<img src="screenshots/10-statistics.png" width="760" alt="Statistics report">\
*⋯ → Statistics report: for the whole library, everything shown or just your selection.*

A self-contained web page with charts and tables: growth, release years, genres, artists, ratings, listening, formats,
tag gaps and records. It is created on your computer and loads nothing from the internet. Tracks of CUE sheets whose audio
file is missing are not counted.

<img src="screenshots/11-recommendations.png" width="760" alt="Recommendations">\
*Optional: artists to discover and albums missing from the artists you like.*

Recommendations are **off by default**. When you turn them on, Atlas sends the names or IDs of up to 40 of your artists,
and of the artists it finds for you, to [MusicBrainz](https://musicbrainz.org) and
[ListenBrainz](https://listenbrainz.org). Ratings, play counts and file names stay on your computer.

## Presets and themes

- **65 built-in presets** for one, two and three columns, new arrivals and the city, plus your own. A preset stores the
  complete panel. Export and import them to share. *Use for new panels* makes the current look the default.
- **24 color themes** plus your own: light and dark, retro (C64, Amiga, NES, LCARS …) or colors taken from the album art.
- The cover as a blurred background, or a transparent panel that shows your layout behind it.

<img src="screenshots/12-themes.png" width="700" alt="Color themes">\
*Light, Album art, Cyberpunk (preset “Neon City”), LCARS, Amiga Workbench and C64.*

## Requirements

- foobar2000 2.0 or newer, 64-bit or 32-bit, on Windows 10 or 11
- Ratings, play counts and *date added* need the Playback Statistics component (foo_playcount)

## Installation

1. Download `foo_atlas-<version>.fb2k-component` from the [releases](../../releases/latest).
2. Double-click it, or use *Preferences → Components → Install…*, and restart foobar2000.
3. Add the panel:
   - **Default UI:** *View → Layout → Enable layout editing*, right-click an area, *Add New UI Element → Media Library
     Viewers → Atlas Library Tree*.
   - **Columns UI:** *Preferences → Columns UI → Layout*, add *Atlas Library Tree* (category *Panels*).
4. Click ⋯ at the top right and pick a preset.

## Usage

Atlas sends what you click to a playlist called *Library Viewer Selection*. Click its name at the top right to choose another
one, create a new one or use one playlist per view. All panels share this playlist; with *Only for this panel* in the same
menu, a panel gets its own.
If a click should only select, switch off ⋯ → *Panel → Click sends to the target playlist*.

| Action | Effect |
|---|---|
| Click, Enter | Send to the target playlist (in linked columns: filter the next one) |
| Double-click, Ctrl + Enter | Send and play |
| Middle-click, Shift + Enter | Add to the active playlist |
| Ctrl + Shift + Enter | Send to a new playlist |
| Ctrl + Q | Add to the playback queue |
| Ctrl + F, or just type | Search |
| Alt + Down in the search field | Earlier searches |
| Ctrl + L | Show the playing track |
| Ctrl + wheel | More or fewer covers per row |
| Alt + Left / Right | Previous / next theme |
| F11 | Fullscreen |
| F1 | All keys and mouse actions |
| Right-click | Everything about the entry |
| ⋯, or right-click on an empty spot | Everything about the panel |

Maps: drag to move, wheel to zoom, *Home* shows everything.

Settings: *Preferences → Media Library → Atlas Library Tree*, among them the language (a translation of your own is possible
too) and the folder for cache and reports. For your own keyboard shortcuts, see *View → Atlas
Library Tree* in the main menu.

## Feedback

Bug reports and suggestions are welcome, in the [issues](../../issues) or in the
[Hydrogenaudio forum thread](https://hydrogenaudio.org/index.php/topic,130371.0.html).

## Credits

Chinese translation: Xyun provided the terms and reviewed the texts.

## License

Copyright (c) 2026 Stefan Eireiner. All rights reserved. The component is free of charge; the unmodified package may
be passed on. See [LICENSE.txt](LICENSE.txt). This repository contains documentation and releases only; the source code
is not published.

Third-party software used by the component (the foobar2000 SDK, pfc and libPPUI, the Columns UI SDK and WTL) is listed
with its licenses in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
