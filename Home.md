The big update that was promised finally got released, the UI overhaul looks great although ideally it would be similar to Windows on Linux but that'll be for another day. I suspect Linux testing will be complicated due to different window managers being used.

Since this release the following has been added to the code:
* Network issue resilience. Rather than things crashing when a network problem is encountered it will be attempted again.
  * All network calls are now routed through QBittorrentService rather than the qbittorrent-net-client library directly
* Network & Debug log added
  * Allows filtering on specific URLs
  * Code added to automatically 'stick' to the bottom of the log
* Requests for information about a previously selected torrent now properly come to a halt (only noticed it thanks to the network logger)
* Roslyn code analyzer now takes care of notifying the UI of changes rather than multiple lines of reactive or basic C# code thanks to the `[PropertyChanged]` and `[AutoProxyPropertyChanged]` attributes resulting in the needed code being generated.
  * This is purely to reduce the amount of code to maintain - `PreferencesWindowViewModel` for example managed to shed 2000 lines or so thanks to it!)
* Debug logger (see what's being reported on about what's going on behind the UI, it should assist in debugging when users have a reproducible problem)
* Statusbar visually has some more space to breath now and properly updates once again
* Whole bunch of 'warnings' from resharper have been resolved to reduce IDE clutter a little bit (there's plenty left)