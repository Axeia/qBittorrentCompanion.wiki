This page is used as a staging ground for future patch notes accompanying the next release. 

Features listed here are likely to be (possibly partially) finished in the most recent code base but aren't in any release yet. 

--

Tried adding Avalonia's new markdown support - turns out it required a commercial license.
Tried adding Avalonia.Markdown (third party) - but ran into dependency 'hell' with the SVG NuGet and Avalonia.MarkDown wanting different versions of certain things. So QBC for now will stick to its own grab bag of formatting and simplified HTML parser.

## New
* **System Tray support**<br/>
  QBC no longer simply closes when the 'X' is clicked, it disappears into the system tray instead.<br/>
  The system tray can be used to:
  * Restore the QBC window(s), or hide them (similar to pressing the X)
  * Add torrents (through files or links)
  * Toggle the alternative speed limit (*a little buggy)
  * Quickly access the global speed limits
  * Pause or Resume all paused torrents 

*QBC uses the qbittorrent-net-client library and it has a small bug where alternative speed limits are reported as false on updates making this not very reliable (it doesn't update if it's changed outside QBC). I have made a pull request resolving this issue so hopefully it will be resolved on the underlying libraries end in the future.

## Tweaks
* The download/upload speed on the bottom bar now have a tooltip.

## Bugs squashed
* Toggling the alt speed limit from the bottom bar now actually works
  * No longer spams network requests for change if the value displayed doesn't match the host value

## Code changes
* `ServerStateViewModel` now gets updated instead of overwritten
* `MainWindowViewModel` no longer has a `UpdateServerState` method, instead `ServerStateViewModel` got its own `Update()` method

## Other


