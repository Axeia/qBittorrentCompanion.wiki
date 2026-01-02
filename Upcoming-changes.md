This page is used as a staging ground for future patch notes accompanying the next release. 

Features listed here are likely to be (possibly partially) finished in the most recent code base but aren't in any release yet. 

--

This update mainly addresses the log-in problem that was reported in issue #4 as well as adding support for notifications (although they're not used anywhere yet).
I'll spare you from the details, but the log-in problem didn't occur in my testing environment. Only in 'releases' and it took me a while to track down what the cause was. Fixing it result in some changes in how I publish things, as did adding support for notifications.

## New
* Notifications can be enabled from the local settings window. They come in a "In app" and "native" variant. The native notifications will show even when the app is hidden in the system tray and may overlay other applications, even full screen games.
  * Which events (Torrent added, Finished download, Connection lost) trigger which type of notification can be customized.  By default only "In app" notifications for finished downloads are shown.

## Tweaks

## Bugs squashed

## Code changes
* Cleaned up multiple bindings that had more braces than they needed (didn't actually cause errors, just neater without them).

## What's next
