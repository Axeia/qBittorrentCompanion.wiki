This page is used as a staging ground for future patch notes accompanying the next release. 

Features listed here are likely to be (possibly partially) finished in the most recent code base but aren't in any release yet. 

--

The last two updates were minor updates addressing open tickets, this is a bigger one introducing a new feature - multi-language support! 
As an added bonus, syntax highlighting for regular expressions has been restored.
The translation might not line up with qBittorrent itself as I'm unsure how much I'm allowed to copy it due to licensing (GPLv3 for qb, MIT for QBC) so the translation to Dutch was done by myself.

## New
* Main menu option to select the preferred language

## Tweaks
* Some typos have been fixed, in some places the grammar has been improved

## Bugs squashed
* Issue #7 resolved "Open destination directory stopped functioning"
* Syntax highlighting functionality has been restored
* Pieces in torrent info view now showing properly (was missing the size of pieces)
* Column configuration of the Torrents view should be customizable again (which columns were supposed to be shown/hidden didn't get saved properly, might have affected other settings as well).

## Code changes (only of interest to developers)
* Pretty much all .AXAML files have been updated to use the multi language support
  * As did some ViewModels
* TorrentInfoViewModel now correctly uses the 'forced' Prefix [F] for all options
* Simplified MainWindow graph overlay layout and allowed it to better scale with "Save" button text
* Where previously text was inserted into the XML element itself the attribute is now used instead (Needed change for translation support)
* TorrentsViewModel command assignment now done directly instead of in the class constructor (easier to read/maintain)

## What's next
TBD - Might look into adding an auto updating feature.