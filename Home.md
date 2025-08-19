The big update that was promised finally got released, the UI overhaul looks great although ideally it would be similar to Windows on Linux but that'll be for another day. I suspect Linux testing will be complicated due to different window managers being used.

The next release focuses on cleaning up the code base, adding logging, network request hardening along with some minor bug fixing / tweaks. This will be a bit of a stealthy update. Bugs you might not have noticed where there are fixed. Some minor features help things smooth over are added and some things that are hidden by default (can be enabled in the settings).

Since the previous 'release' the following changes have been made:
* **New**
  * Debug and network log, can be enabled through `View > Show logging`
    * Network log added, See what interactions are going on with the qBittorrent WebUI
      * Allows filtering on specific URLs
    * Network issue resilience. Rather than the whole app crashing connection attempts will be retried and when failing too many times lead to a  'proper' disconnect
    * Debug log
      * Keeps track of what the application is up to *(Mostly added to aid in debugging)*
* **Bug fixes**
  * Requests for information about a previously selected torrent now properly come to a halt (thanks to insight gained from the network logger)
  * "All" option for tags filtering has been restored
  * Status bar displays/updates general stats again
  * Files should now launch under Linux
  * Search controls now properly update to reflect the search ended if the API signaled that to be the case
  * Right clicking a torrent to create a rule now actually functional
* **Tweaks**
  * Status bar slightly increased in size to give the icons on it some space free space around them
  * Torrent Details (the tabs with information about the selected torrent) are now hidden when no torrent is selected
  * Transfers tab now displays the amount of filtered torrents and torrents
  * Search (on the search tab) automatically disables and displays a useful message if there's no search plugins installed
    * Some minor visual changes were made as well
* **Code changes**
  * Dozens of Resharper 'warnings' have been resolved (not exhaustive, a lot remain)
  * Roslyn code analyzer adds the needed code for notifying the UI of changes through the use of `[PropertyChanged]` and `[AutoProxyPropertyChanged]` attributes (reduced code base by thousands of lines)
  * Switched launching files from QBC's own "PlatformAgnosticLauncher" to Avalonia's cross platform code (no need to reinvent the wheel)
  * Resolved unresolved binding warnings
    * Debugging output should be a lot easier to read now
  * Plugin system overhauled, plugins now fully separated from the UI and should be easier to develop
    * Rather confusing class nesting now resolved by moving relative properties one class up
  * Properly utilizes rid returned by qBittorrent rather than keeping track of it independently 