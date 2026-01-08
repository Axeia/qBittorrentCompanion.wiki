This page is used as a staging ground for future patch notes accompanying the next release. 

Features listed here are likely to be (possibly partially) finished in the most recent code base but aren't in any release yet. 

--

As expected from the preliminary notification work in the previous patch this version focuses on adding notification support. 

## New
* Notifications can be enabled from the local settings window. They come in a "In app" and "native" variant. The native notifications will show even when the app is hidden in the system tray and may overlay other applications, even full screen games.
  * Which events (Torrent added, Finished download, Connection lost) trigger which type of notification can be customized.  By default only "In app" notifications for adding torrents is shown.
  * Native notifications can be 'suspended' to prevent them for distracting or getting in the way of other tasks. This can be done through the system tray icon and/or `Local settings > Notifications`


## Tweaks
* Transfers main tab
  * General sub-tab 
    * The torrent name is now overlayed on top of the progress bar
  * Context menu for a torrent - icons for quickly adding a category/tag now fit in better

## Bugs squashed

## Code changes
* NotificationService added, uses the singleton model to allow synchronized changes from both settings and the system tray.

## What's next
Most likely I'll improve the handling of connection issues allowing for a graceful automatic reconnect option.