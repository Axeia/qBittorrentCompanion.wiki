The big update that was promised finally got released, the UI overhaul looks great although ideally it would be similar to Windows on Linux but that'll be for another day. I suspect Linux testing will be complicated due to different window managers being used.

The next release focuses on cleaning up the code base, adding logging, network request hardening along with some minor bug fixing / tweaks.

Since the previous 'release' the following changes have been made:
* **New**
  * Debug and network log, can be enabled through `View > Show logging`
    * Network log, useful to see what interactions are going on with the qBittorrent WebUI
      * Allows filtering on specific URLs
    * Network issue resilience. No longer should the whole app crash on the first network connection hiccup, it ought to just retry it.
    * Debug log
      * Keeps track of what the application is up to *(Most likely it will come in handy when users run into locally reproducible problems)*
* **Bug fixes**
  * Requests for information about a previously selected torrent now properly come to a halt
  * "All" option for tags filtering has been restored
  * Status bar displays/updates some general stats again
  * Files should now launch under Linux
* **Tweaks**
  * Status bar slightly increased in size to give the icons on it some space free space around them
* **Code changes**
  * Dozens of Resharper 'warnings' have been resolved (not exhaustive, a lot remain)
  * Roslyn code analyzer adds the needed code for notifying the UI of changes through the use of `[PropertyChanged]` and `[AutoProxyPropertyChanged]` attributes (reduced code base by thousands of lines)
  * Switched launching files from "PlatformAgnosticLauncher" to Avalonia's own cross platform code