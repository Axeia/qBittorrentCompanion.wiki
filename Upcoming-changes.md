The next update in the works will introduce local searches which are a lot faster. Full compatibility with qBittorrent search plugins is the aim (no need to reinvent the wheel). I don't think qBittorrents offer a way to 'download' plugins through the WebUI so I'll either have to ship qBittorrent Companion with it, implement some kind of installer or give instructions on where to place the required file(s).

Future patch notes.

## New
* Local search feature (python 3 must be installed for it to work)
* Local search plugin manager window
<br/>QBC uses the same plugins as qBittorrent itself, the same method of copy pasting them into the `nova3/engines/` folder can be used
  * Search plugin manager features:
    * Opening the plugins folder 
    * Providing a list of installed plugins and an option to delete them
      * This list is automatically kept to date, as soon as a plugin is placed in the folder it will show up
    * "Purge" option to delete .py files that weren't recognized as plugins
    * An 'installer' that lists the plugins from [qBittorrent's github wiki](https://github.com/qbittorrent/search-plugins/wiki/Unofficial-search-plugins) that will download them straight into the right folder with the click of a button

>[!NOTE]
> Due to local searches running on your QBC device rather than the host please keep any legal implications that might involve in mind (if the devices are in different regions)

>[!WARNING]
> Search plugin .py files are by third parties. Presumably they're safe to use but few safe guards are in place.

## Bug fixes
* Resolved issue (#3) that caused my own environmental settings to show up in debug info
* No longer crashes when no tags are set in qbittorrent (#3)

## Tweaks
* Added icons to Main Window tabs 
  * Allows the Search Tab to change its icon depending on mode it is set to
* Added count of installed plugins to the button opening the plugin window
* Removed filter icon from filters header on search tab (confusing for the icon for plugins to double as a button but the filter button not doing anything)
* RSS rule plugin tab and bar now have the same appearance in all instances
* RSS Feeds - Merged RSS Feeds article details/description into a single tab 
  * The RSS Rule Plugin now shares tabs with the new combination (greatly simplifies code, and is more consistent with other tabs)

## Code changes
* To facilitate both remote and local searches `SearchPluginsViewModel` is now `SearchPluginsViewModelBase` with the descendants `LocalSearchPluginsViewModel` and `RemoteSearchPluginsViewModel`
* `RemoteSearchPluginViewModel` was kept as is, but `LocalSearchPluginViewModel` now enherits from it
* `SearchPluginService` was renamed to `RemoteSearchPluginService` and `LocalSearchPluginService` was created (these two however share so little functionality that there is no inheritance)

##Other
Due to use of qBittorrents search plugin system directly qBittorrent Companion isn't just MIT licensed anymore. The nova3 folder and its content fall under the GPLv3 license.
My implementation of it has been developed has been developed independently as to avoid being a derivative work so I can keep the rest of the code under the MIT license.

