This page is used as a staging ground for future patch notes accompanying the next release. 

Features listed here are likely to be (possibly partially) finished in the most recent code base but aren't in any release yet. 

--

This update mainly addresses the log-in problem that was reported in issue #4 as well as adding support for notifications (although they're not used anywhere yet).
I'll spare you from the details, but the log-in problem didn't occur in my testing environment. Only in 'releases' and it took me a while to track down what the cause was. Fixing it result in some changes in how I publish things, as did adding support for notifications.

## New
* System level notifications - QBC should now be able to create native notifications in Windows (or Linux, but untested). They are however not used for anything just yet (I wanted to push this update as it should fix the login problem).

I do realize that system level notifications can be very intrusive so that the option to have none at all remains (and perhaps add a 'no notifications' quick toggle for the gamers amongst us that don't want them popping up in the heat of battle).

## Tweaks
* Debugging now uses a more reliable way to write the Logs to the right directory.
* Search tab items
* Upon hitting a 403 (Access forbidden) error from the qBittorrent API instead of retrying a couple of times QBC should now immediately give up.
(Should reduce the likelihood of getting IP banned by qBittorrent when supplying the wrong credentials as well as allowing re-entry more quickly)
* Changed torrent file text input "clear" button to be 'FilterDismiss' icon rather than a X (to avoid confusion with the close window button just above it in some cases)
  * Similarly, changed the clear filters icon on the dropdown button to the FilterDismiss icon (previously an eraser). 

## Bugs squashed
* Issue #4 is hopefully resolved

## Code changes
* Build instructions got changed to avoid trimming overly eagerly trimming files (larger build size, but at least they work). Updated the main readme with the new command.
* Minor version bump to some NuGet packages

## What's next
Now that native notification support was added the next step is to make them usable by extending the local settings and letting you get (optional) notifications for various events occurring.