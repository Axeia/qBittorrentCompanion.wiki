I use this page to prepare the patch notes to accompany the next release. 

Features listed here are likely to be (possibly partially) finished if you were to compile the source yourself but aren't part of the latest release just yet.

# New version
The next update in the works will introduce the option to use local searches. Remote searching (proxied through qBittorrent itself) will remain available and will remain the default option. 

To avoid reinventing the wheel qBittorrent Companion utilizes the exact same plugins as qBittorent itself. Any plugins you're familiar with should work locally as well. In fact, literally copying the .py file from the host plugin folder to the local plugin folder would make it available locally. However, there's an even easier way - the local plugin manager lists dozens of plugins that can be installed with a single click (the list is automatically fetched from the qBittorrent GitHub wiki).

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

