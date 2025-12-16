This page is used as a staging ground for future patch notes accompanying the next release. 

Features listed here are likely to be (possibly partially) finished in the most recent code base but aren't in any release yet. 

--

An update that ran into a lot of problems
* I tried adding Avalonia's new markdown support - turns out it required a commercial license.
* Tried adding Avalonia.Markdown (a third party alternative) - but ran into dependency 'hell' with the SVG NuGet and Avalonia.MarkDown wanting different versions of certain things. So QBC for now will stick to its own grab bag of formatting and simplified HTML parser.
* Tried building the release - more problems
  * This was the main trigger for me to make a relatively large charge in the underlying code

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
* What was formerly a project within the solution `AutoPropertyChangedGenerator` is now split off into its own project (and NuGet package) `RaiseChangeGenerator`. 
  * Attributes are consolidated into one file rather than a file per attribute (greatly reducing the number of generated file and making it easier to track errors down
  * Consistent line endings (no longer will visual studio trigger a warning about these)
  * Various other minor changes and improvements
* (M)any files that used the the generator had to be updated to use the new clearer syntax (just [RaiseChange] rather [AutoPropertyChanged]).

## What's next
Hopefully I'll get to resolve the current open issue (awaiting more information) and I might have a look 

