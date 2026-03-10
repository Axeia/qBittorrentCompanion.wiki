This page is used as a staging ground for future patch notes accompanying the next release. 

Features listed here are likely to be (possibly partially) finished in the most recent code base but aren't in any release yet. 

--
Version numbering simplified, got rid of the -alpha postfix.
The 'about' window got revamped and scales properly/looks better.
Big changes under the hood to resolve a lot of warnings in the development environment.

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
* Improved hyperlink vertical alignment
* 

## Bugs squashed
* Vertical alignment of hyperlinks fixed
* About window vertical sizing fixed

## Code changes (only of interest to developers)
* Made some changes in preparation for Avalonia 12.0.0 (mostly Checked/Unchecked events replaced with IsCheckedChanged)
* qBittorrentCompanion.Browser removed - Causing issues every now and then. Considered using it for a 'preview' someday but for now it's more trouble than it's worth.
* Although technically not directly part of this project `RaiseChangeGenerator` got overhauled. It should no longer results in generating any files with warnings.
  * Some other small warnings got resolved as well, 

## What's next
Avalonia 12.0.0 is on preview 2 and I attempted to test it but AvaloniaEdit however is not ready for it yet (which is used for regex highlighting and the JSON logs).
I plan on looking into winget support and perhaps get QBC added to Linux repositories (openSUSE build service?).