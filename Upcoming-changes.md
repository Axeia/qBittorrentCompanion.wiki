This page is used as a staging ground for future patch notes accompanying the next release. 

Features listed here are likely to be (possibly partially) finished in the most recent code base but aren't in any release yet. 

--

Version numbering changed. Up to now it was: 
```
v+year.month.day.hour.minute
(e.g. 26.02.27.16.45)
``` 
However now that I've 'properly' implemented version numbering the format is restricted in what is possible and the hour and minute sections have been merged: 
```
v+year.month.day.hourminute
(e.g. 26.02.27.1645)
``` 

## New
* **Auto update check**
<br/>Upon starting and then once a hour qBittorrent Companion will attempt to connect to GitHub and see if a new version has been released. If there is a new version QBC will let you pick from several options on how to proceed:
  * *Install*
  * *Open GitHub page* - Opens the page of the latest release
  * *Ignore for this session*
  * *Ignore permanently*
  * *Never check for updates*

## Tweaks
* Proper version numbering (it now shows up in process details etc)
* Various little translation improvements 
* Notifications are now translated

## Bugs squashed
* Filter dropdown labels fixed (only visible when the sidebar is hidden), these were showing translation strings rather than the actual translations since the previous update.

## Code changes (only of interest to developers)
* 


## What's next
TBD