I use this page to prepare the patch notes to accompany the next release. 

Features listed here are likely to be (possibly partially) finished if you were to compile the source yourself but aren't part of the latest release just yet.

# New version
This update introduces **local search support**, a faster alternative to remote (proxied) searches via qBittorrent. Remote search remains the default, but if you’ve got Python 3 installed, you can now run the same plugins locally for snappier results.

However if you'd like to speed things up a bit there's now an option to install the very same search plugins locally. qBittorrent doesn't need to sit in the middle anymore to handle the search and as a result slow things down. I've included a diagram at the end of this post that might help clarify it (or lead to further confusion).
But basically everything went like this `QBC search > qBittorrent > torrent site > [qBittorrent > QBC]` with the bit between brackets happening every 2 seconds until there was no more search results to give.

The plugins are the same ones as qBittorrent uses but hopefully easier to obtain through the 'Search Plugin Manager'. You don't have to drop .py files inside a folder (although you can if you want to). The search window has a button that opens the Search Plugin Manager window, from within this window a list of plugins (courtesy of [qBittorrents wiki](https://github.com/qbittorrent/search-plugins/wiki/Unofficial-search-plugins)) is displayed that you can install with a single click.

## New
* **Local search feature**
 (python 3 must be installed for it to work)
  * **Local search plugin manager window**
<br/>QBC uses the same plugins as qBittorrent itself, the same method of copy pasting them into the `nova3/engines/` folder can be used
  <br/>**Search plugin manager features:**
    * Button to open plugins folder 
    * Lists installed plugins and option to enable or delete them
      * This list is automatically updated upon changes in the plugin folder (you paste a plugin there, it will show up immediately)
    * "Purge" option to delete .py files that weren't recognized as plugins
    * 'installer' that lists the plugins from [qBittorrent's github wiki](https://github.com/qbittorrent/search-plugins/wiki/Unofficial-search-plugins) that will download them straight into the right folder with the click of a button
  * Option to manually add a URL targetting .py search plugin file (will download it and place it in the right folder)
* **Remote search plugin manager window**
  * All features that were added for local search plugins were added for remote plugins as well wherever possible. The same single click installer, linking to a .py url etc. 
* **Improved Debugging**
  * To aid in debugging if QBC crashes it should now create a .txt file with the reason in /Logs/
  * All changes to `ConfigApp.json` file are now logged in the in-app log panel added in the last update

>[!NOTE]
> Due to local searches running on your QBC device rather than the host please keep any legal implications that might involve in mind (if the devices are in different regions)

>[!WARNING]
> Search plugin .py files are by third parties. Presumably they're safe to use but few safe guards are in place.

## Bug fixes
* Resolved issue (#3) that caused my own environmental settings to show up in debug info
* No longer crashes when no tags are set in qbittorrent (#3)
* Progress indicator on the tab no longer shows up randomly

## Tweaks
* **RSS rule plugin [tab] bar** 
  * Now consistent in appearance everywhere it shows up (all main tabs)
* **Main Window tabs** 
  * Added icons
    * Allows the Search Tab to change its icon depending on mode it is set to
    * Makes the tabs wider increasing accessibility
* **Search**
  * **Search plugin manager** 
    * Button to open it now has the number of installed plugins next to the icon
    * Brought up to with the local search plugin manager, meaning it now has the same layout with a secondary column to one-click install plugins
    * Warnings can now be (permanently) dismissed
  * Filter icon now reflects search mode
  * Vastly improved information messages
  * New informative message when no plugins are installed
* **RSS Feeds**
  * Merged RSS Feeds article details/description into a single tab 
  * The RSS Rule Plugin pane now shares tabs with the new combination (greatly simplifies code, and is more consistent with other tabs)

## Code changes
* To facilitate both remote and local searches `SearchPluginsViewModel` is now `SearchPluginsViewModelBase` with the descendants `LocalSearchPluginsViewModel` and `RemoteSearchPluginsViewModel`
* `RemoteSearchPluginViewModel` was kept as is, but `LocalSearchPluginViewModel` now enherits from it
* `SearchPluginService` was renamed to `RemoteSearchPluginService` and `LocalSearchPluginService` was created (these two however share so little functionality that there is no inheritance)
* The remote and local search plugin windows are now longer very distinct xaml files.
  * They're very simple containers now that host SearchPluginControl.xaml which intelligently (depending on viewmodel) changes a few controls but mostly reuses the same layout/code for both windows
* More documentation added in the form of comments
* Removed `NullToBoolConverter`, Avalonia's own ObjectConverter.IsNotNull does the same thing
* **Code cleanup**
  * Removed unused classes that contained a lot of warnings making for a much cleaner build process
  * Various other warning related changes that should not affect functionality but now make for what should be a 100% clean build process

## Other
The nova3 plugin system is sourced directly from qBittorrent and falls under GPLv3. All QBC code interacting with it has been developed independently and remains MIT-licensed.

## Next Release
The next release is likely to add the ability to minimize to tray and to monitor a folder for .torrent folders to be added automatically.

## Diagram 
```mermaid
sequenceDiagram
    participant QBC as QBC
    participant QB as qBittorrent
    participant Site as Torrent Site

    %% First flow: qBittorrent-mediated search
    Note over QBC,Site: Remote Search Plugin

    QBC->>QB: Search for "this"
    QB->>+Site: Request "this" results

    loop While more pages
        Site-->>-QB: Return next page
    end
    Site->>QB: Last page

    loop Every 2 seconds
        QBC->>QB: Got any results?
        QB-->>QBC: Return results (more coming)
    end
    QB->>QBC: That was all of it

    %% Second flow: direct browser-to-site search
    Note over QBC,Site: Local Search Plugin

    QBC->>Site: Search for "this"
    loop While more pages
        Site-->>QBC: Return next page
    end
    Site->>QBC: Last page

```
