This page is used as a staging ground for future patch notes accompanying the next release. 

Features listed here are likely to be (possibly partially) finished in the most recent code base but aren't in any release yet. 

--

The version numbering got simplified for matching reasons, got rid of the -alpha postfix. The 'about' window got revamped should no longer have parts of it hidden, there were also a lot of big changes under the hood just to keep the code base [c]lean but they shouldn't affect any functionality.

I noticed qBittorrent itself allows hiding of the Search and RSS tabs and added the same thing to QBC.

## New
* Option to hide tabs other than 'Transfers'

## Tweaks
* Improved hyperlink vertical alignment
* Various translation improvements

## Bugs squashed
* About window now properly scales to fit content 
* Fixed local search not working if a search plugin had a name not matching its file name (like the Nyaa.si search plugin and its nyaasi.py file)
* Added missing translation support to large sections of 'Monitor directories' 
  * Restyled certain sections to avoid issues when longer texts are displayed
* Fixed display of ampersands (&)

## Code changes (only of interest to developers)
* Made some changes in preparation for Avalonia 12.0.0 (mostly Checked/Unchecked events replaced with IsCheckedChanged)
* qBittorrentCompanion.Browser removed - Causing issues every now and then. Considered using it for a 'preview' someday but for now it's more trouble than it's worth.
* Although technically not directly part of this project `RaiseChangeGenerator` got overhauled. It should no longer results in generating any files with warnings.
  * Various other warnings got resolved as well (the project should now be pretty clean to load up aside from a few regular level 'messages')

## What's next
Avalonia 12.0.0 is on preview 2 and I attempted to test it but AvaloniaEdit however is not ready for it yet (which is used for regex highlighting and the JSON logs).
I plan on looking into winget support and perhaps get QBC added to Linux repositories (openSUSE build service?).