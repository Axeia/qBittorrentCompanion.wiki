The big update that was promised finally got released, the UI overhaul looks great although ideally it would be similar to Windows on Linux but that'll be for another day. I suspect Linux testing will be complicated due to different window managers being used.

Since this release the following has been added to the code:
* Network issue resilience. Rather than things crashing when a network problem is encountered it will be attempted again.
  * All network calls are now routed through QBittorrentService rather than the qbittorrent-net-client library directly
* Network log added
  * Allows filtering on specific URLs
* Roslyn code analyzer now takes care of notifying the UI of changes rather than multiple lines of reactive or basic C# code thanks to the `[PropertyChanged]` and `[AutoProxyPropertyChanged]` attributes resulting in the needed code being generated.
 * In the short term this may cause some inconvenience as files have to be adjusted and where previously naming was inconsistent will have to be done in a consistent manner
 * In the long run this should pay off by having shorter more readable files (`PreferencesWindowViewModel` managed to shed 2000 lines of code or so thanks to it!)

In the works:
* Debug logger (see what's being reported on about what's going on behind the UI, it should assist in debugging when users have a reproducible problem)

