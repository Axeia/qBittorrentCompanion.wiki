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
  * *Never update* - Update checking gets disabled
  * *Not interested* - No further notifications will be sent regarding this specific update
  * *Remind me next restart* - No further notifications will be sent until QBC is restarted
  * *View details* - Shows the patch notes and a button to open the GitHub release page
  * *Update* - Downloads and installs the update (restarts QBC)

## Tweaks
* Proper version numbering (it now shows up in process details etc)

## Bugs squashed
* Filter dropdown labels fixed (only visible when the sidebar is hidden), these were showing translation strings rather than the actual translations since the previous update.

## Code changes (only of interest to developers)
* 


## What's next
TBD - Might look into adding an auto updating feature.