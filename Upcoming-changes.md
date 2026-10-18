This page is used as a staging ground for future patch notes accompanying the next release. 

Features listed here are likely to be (possibly partially) finished in the most recent code base but aren't in any release yet. 

--

It's been a while, but here we go - another version. 
And since it's a been a while there was quite a few updates to underlying packages which lead to further code changes.
Open issues have been fixed, visuals have been tweaked a little bit, flatpak support still isn't quite there. Turned out to be harder than I thought to automate it and at this point I've forgotten which steps are involved so I'll have to read up again.

## New
* Taskbar icon can display up/down arrows when there's up/downloads in progress (can be enabled/disabled in the options)
* Clicking In App notifications for added/completed torrents (if enabled) will now focus the associated torrent

## Tweaks
* Increased quality of window icons
* Minimize/Maximize/Close buttons no longer rely on the OS (should make it more consistent across Linux/Windows, but basically I have to do it this way due to changes in the latest Avalonia releases)
* Shrunk font size for torrent listings
* Added translations for notifications


## Bugs squashed
* Fixed display text showing translation string rather than the translation itself in various places
* Fixed #9 - Torrent context menu no longer double (or even more) lists categories
* Fixed #10 - App now minimizes properly

## Code changes (only of interest to developers)
* Updated to Avalonia v12
  * v12 broke windows with a custom title bar (all windows in this case), reimplemented how it's handled.
    * Added a new WindowControls control which is the typical minimize/maximize/close buttons, the native ones no longer suffice (probably better for cross platform maintainability anyway)
  * The Notification library is no longer compatible - switched to Avalonia native functionality
  * Replaced all (now) deprecated uses of Watermark on TextBox with PlaceHolderText


## What's next
Flatpak support