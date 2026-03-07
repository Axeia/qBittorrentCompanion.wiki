This page is used as a staging ground for future patch notes accompanying the next release. 

Features listed here are likely to be (possibly partially) finished in the most recent code base but aren't in any release yet. 

--
# Now with a proper installer (and version numbering change)
Version numbering changed. Up to now it was: 
```
v+year.month.day.hour.minute
(e.g. 26.02.27.16.45)
``` 
However now that I've 'properly' implemented version numbering and use Velopack for creating a Windows installer/updater it is much simpler to go with a v`major.minor.patch` type of format like `v0.0.1` which is what this release will be. Velopack also handles the updating if you use the installer. 
If you stick to the old way and just download the zip you should be alert of updates and even be able to upgrade easily from within the app.

## New
* Installer (.exe) for Windows users
* **Auto update check**
<br/>Upon starting and then once a hour qBittorrent Companion will attempt to connect to GitHub and see if a new version has been released. If there is a new version QBC will let you pick from several options on how to proceed:
  * *Install*
  * *No update checks during this session*
  * *Open GitHub page in browser*
  * *Ignore permanently* - Ignores this particular version forever
  * *Never check for updates*
* **.tar.gz build for Linux users** .tar.gz should preserve the executable flag and have QBC ready to use out of the box

## Tweaks
* Proper version numbering (it now shows up in process details etc and integrates better with other tools)
* Various little translation improvements 

## Bugs squashed
* Filter dropdown labels fixed (only visible when the sidebar is hidden), these were showing translation strings rather than the actual translations since the previous update.

## Code changes (only of interest to developers)
* Builds are now created through a script (`release.ps1`) that creates the builds for both supported platforms and creates all the files to be uploaded to GitHub. This includes the files needed for Velopack to function.

## What's next
Look into winget support and perhaps Linux repositories (openSUSE build service?).