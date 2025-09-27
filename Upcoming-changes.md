I use this page to prepare the patch notes to accompany the next release. 

Features listed here are likely to be (possibly partially) finished if you were to compile the source yourself but aren't part of the latest release just yet.

# New version
The last two updates were rather large ones. This one is smaller, focusing on some simpler things.
1) Get the install size down and for there to be far fewer files*
2) Revamp the local settings window
3) Support for monitoring a folder for .torrent files to be automatically added
4) Redo the logo (and logo customization section)

The previous logo was basically the same as qBittorrent, but as an SVG with slightly different colors. The new one is still very much inspired by it, but not a replication. The code behind got a nice cleanup as well and if you don't like it the icon customization options within QBC got an upgrade!
In fact the logo color customization is the main feature of this release. I have iterated on the UI many times before coming up with something I was happy with. It fits a surprising amount of information in a limited space... and it gave me a good excuse to mess about with some animation features / more advanced techniques.

* I didn't realize there was a 'release' folder inside the release folder - so this turned out to be easier than I thought. My apologies for wasting everyone's precious bandwidth before. 

![new logo](https://raw.githubusercontent.com/Axeia/qBittorrentCompanion/refs/heads/main/qBittorrentCompanion/Assets/qbc-logo.svg)

*Sorry light mode users, you're seeing the dark mode icon. It's the only one on GitHub (and thus something I can preview easily) although the app comes with multiple to pick from they're all generated from using this one as the base.

## New
* **Brand new icon**<br/>
  * More distinct from qBittorrent's icon. I don't want to give the false impression that QBC is all that closely associated with it or infringe upon any copyright. The new icon was inspired by the old one and by globe stands (the ones with a world map). 
* **Local Settings** <br/> Revamped to look more like `Preferences`, divided up into tabs<br/>
  It's more of an improved version of the preferences look, so it will likely be restyled in the future
  * **Icon customization** 
    * Multiple presets to pick from, including some generated from the accent color of your OS!
    * Icons can be assigned to dark/light mode separately
    * Icon color schemes are exported as a backup
      * Alternatively, you can share them with others by just sending over a tiny .json file
    * Popular preview sizes all visible at the same time
      * Technically the preview sizes and descriptions are for Windows as I couldn't find the same kind of information for Linux

## Bug fixes
* **Preferences window**
  * Fixed Search bar icon, no longer gets clipped
  * Fixed tab icon spacing
* **Search plugin manager window**
  * Fixed search plugin window not being draggable when clicking on the title bar text 
  * Added missing title bar icon
* **Add/edit Trackers window**
  * Fixed alignment of icon on edit mode button
  * Fixed Close button being vertically over-endowed 
  * Fixed line numbering not lining up with the lines

## Tweaks
* Login window `How to` tab reformatted for a more consistent look

## Code changes
* ColorTestView updated to show both dark and light mode colors simultaneously 
* Build commands simplified (more is specified in `.csproj`)
* [`Avalonia.Svg.Skia`](https://github.com/wieslawsoltes/Svg.Skia) was added
  * Keeping a logo in .axaml and .svg is asking for things to fall out of sync at some point 
  * Simplifies some of the code
* Wherever possible rather than using a `ComboBox.ItemTemplate` now `DisplayMemberBinding` is used instead
* LocalSettingsWindow now has a proper view model / and has been divided up into multiple Views (with their own viewmodels)

## Other
Normally not much is mentioned in this section, this time it's one of the the main points. 
The release zip should be about a fifth of its previous size and instead of files in the triple digits it should be in the double digits. 
