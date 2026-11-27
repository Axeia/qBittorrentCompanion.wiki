This page is used as a staging ground for future patch notes accompanying the next release. 

Features listed here are likely to be (possibly partially) finished in the most recent code base but aren't in any release yet. 

--

Squishing bugs and making things 'work as expected'. 

## New
* Drag/Drop now supports URLs (`magnet:` or `http[s]://`) in addition to **.torrent** files
* 'set as default' option for magnet: links/.torrent files in general settings

## Tweaks
* Added hotkey to focus filter field (<kbd>ctrl+f</kbd>) (and escape now makes the field lose focus)
* Improved formatting of some columns under the transfers tab
* Some grammar/spelling improvements (amongst others, closes #11)
* When no RSS feeds have been added yet the RSS rules tab will now state so (it was rather confusing having an empty space after 'Selected Feeds')
* 'Assign category' under RSS rules now gets translated properly (and fixed the icon getting cut off)
* Adding RSS feed streamlined a bit
* Dragging .torrent files to the App no longer needs the transfers tab focused for it to work
* If the WebUI isn't available on the provided data it should now fail faster
* Hitting enter whilst the login window is open will now attempt to login (an additional option, you're no longer forced to use login button itself)
* Added a splash of color to the icons in context menus
* Spacing improved in certain areas
* Mini filters menu now has a 'show sidebar' button (filters mini menu only shows when the sidebar is hidden)

## Bugs squashed
* Moved some of the formatting out of TorrentsViewModel and into a converter/the view.
* Confirmation/options window title now gets translated
* When adding a new torrent the currently selected torrent stays selected (it undid the selection previously)
* Clicking a "torrent added" or "download completed" notification is supposed to select the associated torrent in the Torrents list, this previously might not have been visible due to active filters or having another tab selected. The right tab is now selected first and any active filters are undone.
* Peers now correctly display the country of origin (displayed the connection type instead before)
* Minimizing to tray and then restoring from tray should no longer trigger a login window
* Add .torrent file / add torrent link buttons should now remain functional after adding a torrent from outside the app

## Code changes (only of interest to developers)
* Drag/Drop got moved to MainWindow as it stopped working from TorrentsView for unknown reasons.
* Fixed various XML errors
* Release script tweaked to be more reliable and now properly uploads windows files

## What's next
Flatpak support