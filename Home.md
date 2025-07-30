The big update that was promised finally got released, the UI overhaul looks great although ideally it would be similar to Windows on Linux but that'll be for another day. Complications with window decorations.

Since this release the following has been added to the code:
* Network issue resilience rather than things crashing and not retrying when a network problem is encountered it will be attempted again.
  * All network calls are now routed through QBittorrentService rather than the qbittorrent-net-client library directly
* Network log added
  * Allows filtering on specific URLs
* Roslyn code analyzer now takes care of notifying the UI of changes rather than multiple lines of reactive or basic C# code thanks to the [PropertyChanged] attribute resulting in the needed code being generated.
 * In the short term this may cause some inconvenience as files have to be adjusted and where previously naming was inconsistent will have to be done in a consistent manner
 * In the long run this should pay off by having shorter more readable files (PreferencesWindowViewModel managed to shed 2000 lines of code or so thanks to it!)

In the works:
* New attribute for proxy properties to reduce code clutter further
* Debug logger (see what's being reported on about what's going on behind the UI, maybe assist in debugging)

