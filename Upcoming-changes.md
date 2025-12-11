This page is used as a staging ground for future patch notes accompanying the next release. 

Features listed here are likely to be (possibly partially) finished in the most recent code base but aren't in any release yet. 

--

This is going to be a small update, I had bigger plans but it didn't work out.
I tried adding Avalonia's new markdown support - turns out it required a commercial license.
Tried adding Avalonia.Markdown (a third party alternative) - but ran into dependency 'hell' with the SVG NuGet and Avalonia.MarkDown wanting different versions of certain things. So QBC for now will stick to its own grab bag of formatting and simplified HTML parser.

So instead if something more substantial it's some more minor tweaks and fixes... or so I thought, until I ran into a problem with my code generator. 
That's now split off into a separate project.

## New
* **System Tray support**<br/>
  QBC no longer simply closes when the 'X' is clicked, it disappears into the system tray instead.<br/>
  The system tray can be used to:
  * Restore the QBC window(s), or hide them (similar to pressing the X)
  * Add torrents (through files or links)
  * Toggle the alternative speed limit (*a little buggy)
  * Quickly access the global speed limits
  * Pause or Resume all paused torrents 

*QBC uses the qbittorrent-net-client library and it has a small bug where alternative speed limits are reported as false on updates. This prevents me from updating it to reflect the state if the change originated from outside QBC. I have made a pull request resolving this issue so with a little bit of luck I can fix this later on.

## Tweaks
* The download/upload speed on the bottom bar now have a tooltip
* Information icon in the Icon Customization section now has the right (faded) color

## Bugs squashed
* Toggling the alt speed limit from the bottom bar now actually works
  * No longer spams network requests for change if the value displayed doesn't match the host value

## Code changes
* `ServerStateViewModel` now gets updated instead of overwritten
* `MainWindowViewModel` no longer has a `UpdateServerState` method, instead `ServerStateViewModel` got its own `Update()` method

## What's next
Hopefully I'll get to resolve the current open issue (awaiting more information) and I might have a look 

