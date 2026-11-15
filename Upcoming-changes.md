This page is used as a staging ground for future patch notes accompanying the next release. 

Features listed here are likely to be (possibly partially) finished in the most recent code base but aren't in any release yet. 

--

A mostly 'polish' release making some things a bit prettier and tidying up the code behind it.

## New
* Added hotkey to focus filter field (<kbd>ctrl+f</kbd>)
* Drag/Drop now supports URLs (`magnet:` or `http[s]://`) in addition to **.torrent** files
* 'set as default' option for magnet: links/.torrent files in general settings

## Tweaks
* Improved formatting of some columns under the transfers tab
* Some grammar/spelling improvements (amongst others, closes #11)
* When no RSS feeds have been added yet the RSS rules tab will now state so (it was rather confusing having an empty space after 'Selected Feeds')
* 'Assign category' under RSS rules now gets translated properly (and fixed the icon getting cut off)
* Adding RSS feed streamlined a bit
* Dragging .torrent files to the App no longer needs the transfers tab focussed for it to work
* If the WebUI isn't available on the provided data it should now fail faster
* Hitting enter whilst the login window is open will now attempt to login (an additional option, you're no longer forced to use login button itself)
* Added a splash of color to the icons in context menus
* Spacing improved in certain areas

## Bugs squashed
* Moved some of the formatting out of TorrentsViewModel and into a converter/the view.
* Conformation/options window title now gets translated

## Code changes (only of interest to developers)
* Drag/Drop got moved to MainWindow as it stopped working from TorrentsView for unknown reasons.

## What's next
Flatpak support