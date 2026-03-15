This page is used as a staging ground for future patch notes accompanying the next release. 

Features listed here are likely to be (possibly partially) finished in the most recent code base but aren't in any release yet. 

--

This version updates some things under the hood and adds some options aimed at platform specific support (something for both Windows and Linux users, although different things). Translation support has once again improved and the statusbar now has tooltips for everything on it.

## New
* Flatpack support - For the Linux users, an easy way to install QBC (it should show up in flathub sooner or later as well).
* Winget support - For the Windows users (easy updates through winget), or at least as soon its [gets approved](https://github.com/microsoft/winget-pkgs/pull/348198#issuecomment-4051662017)

## Tweaks
* Statusbar tooltips added where they were missing 
* Statusbar tooltips translation support added
* Various translation improvements
* Added some minor spacing to the seeds and peer columns under the `Transfers` tab
* Default icon color scheme updated

## Bugs squashed
* When removing a torrent the "added torrent" notification is no longer triggered
* Due to limitations (or my limited knowledge, either is possible) I can't get QBCs icon customization to update the system icon (such as the one used for the .exe itself and what shows up in the start menu/explorer). I can however update it once to match the default icon which is what this update will do.
* Linux distro's that provide arguments wrapped in single quotes should no longer fail to add files/links (trusting Gemini here that it's a possible issue), haven't run into it nor has anyone reported it yet.

## Code changes (only of interest to developers)
* *Release script (`release.ps1`)* 
<br/> Added section to build flatpack (allows Linux users to easily install QBC, it should even appear in the flatpack store (for us Linux mint users)
<br/> Added wingetcreate section (allows easy updating through winget on windows)
* Removed redundant qbc-logo.ico file (qBittorrentCompanion.Desktop.csproj now references the main qBitorrentCompanions icon)

## What's next
To be determined