The next update in the works will introduce local searches which are a lot faster. Full compatibility with qBittorrent search plugins is the aim (no need to reinvent the wheel). I don't think qBittorrents offer a way to 'download' plugins through the WebUI so I'll either have to ship qBittorrent Companion with it, implement some kind of installer or give instructions on where to place the required file(s).

Future patch notes.

**New**
* Added an option to use local searches, not proxying the search through qBittorrent greatly speeds it up
  * The same plugins as qBittorrent itself uses are used so you need to have python 3 installed for it to work
  * If you use the local search feature please be aware it runs on your own device (not on the host), so if accessing torrent sites is illegal where you reside do not use this feature

**Bug fixes**
* Resolved issue (#3) that caused my own environmental settings to show up in debug info
* No longer crashes when no tags are set in qbittorrent (#3)

**Tweaks** 
* Added icons to mainwindow tabs (allows the new local search feature to communicate which mode it is set to)
* Added count of installed plugins to the window opening the plugin window

**Code changes**
* To facilitate local and remote searches the old remote class has had a chunk of its functionality moved to a base class of which both the local and remote search classes now inherit. 

**Other**
Due to use of qBittorrents search plugin system directly qBittorrent Companion isn't just MIT licensed anymore. The nova3 folder and its content fall under the GPLv3 license.
My implementation of it has been developed has been developed independently as to avoid being a derivative work so I can keep the rest of the code under the MIT license.

