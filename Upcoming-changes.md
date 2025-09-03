The next update in the works will introduce local searches which are a lot faster. Full compatibility with qBittorrent search plugins is the aim (no need to reinvent the wheel). I don't think qBittorrents offer a way to 'download' plugins through the WebUI so I'll either have to ship qBittorrent Companion with it, implement some kind of installer or give instructions on where to place the required file(s).

Future patch notes.

## New
* Local search feature (python 3 must be installed for it to work)
* Local search plugin manager window
<br/>QBC uses the same plugins as qBittorrent itself, the same method of copy pasting them into the `nova3/engines/` folder can be used
  <br/>**Search plugin manager features:**
  * Button to open plugins folder 
  * Providing a list of installed plugins and an option to delete them
    * This list is automatically kept to date, as soon as a plugin is placed in the folder it will show up
  * "Purge" option to delete .py files that weren't recognized as plugins
  * 'installer' that lists the plugins from [qBittorrent's github wiki](https://github.com/qbittorrent/search-plugins/wiki/Unofficial-search-plugins) that will download them straight into the right folder with the click of a button
* All changes to ConfigApp file are now logged

>[!NOTE]
> Due to local searches running on your QBC device rather than the host please keep any legal implications that might involve in mind (if the devices are in different regions)

>[!WARNING]
> Search plugin .py files are by third parties. Presumably they're safe to use but few safe guards are in place.

## Bug fixes
* Resolved issue (#3) that caused my own environmental settings to show up in debug info
* No longer crashes when no tags are set in qbittorrent (#3)
* Progress indicator on the tab no longer shows up randomly

## Tweaks
* RSS rule plugin tab and bar now are now consistent in appearance between all tabs
* Main Window tabs now feature icons
  * Allows the Search Tab to change its icon depending on mode it is set to
  * Makes them a bit wider which is better for accessibility
* **Search**
  * **Plugin manager** 
    * Button to open it now has the number of installed plugins next to the icon
  * Removed filter icon from filters header (the icon in the same window being a button once but not the other time was inconsistent and confusing)
  * New informative message when no plugins are installed
* **RSS Feeds**
  * Merged RSS Feeds article details/description into a single tab 
  * The RSS Rule Plugin pane now shares tabs with the new combination (greatly simplifies code, and is more consistent with other tabs)

## Code changes
* To facilitate both remote and local searches `SearchPluginsViewModel` is now `SearchPluginsViewModelBase` with the descendants `LocalSearchPluginsViewModel` and `RemoteSearchPluginsViewModel`
* `RemoteSearchPluginViewModel` was kept as is, but `LocalSearchPluginViewModel` now enherits from it
* `SearchPluginService` was renamed to `RemoteSearchPluginService` and `LocalSearchPluginService` was created (these two however share so little functionality that there is no inheritance)
* More documentation added in the form of comments
* Removed `NullToBoolConverter`, Avalonia's own ObjectConverter.IsNotNull does the same thing

## Other
Previously all of QBC was MIT licensed, the exception to this from now on is that everything inside the `nova3` folder is GPLv3 licensed.
The folder contains code straight from qBittorrent's search plugin implementation. Code interacting with it in QBC has been developed independently as to avoid being considered a derivative work (avoids licensing issues).

