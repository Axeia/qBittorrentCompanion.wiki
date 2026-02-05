This page is used as a staging ground for future patch notes accompanying the next release. 

Features listed here are likely to be (possibly partially) finished in the most recent code base but aren't in any release yet. 

--

The last two updates were minor updates addressing open tickets, this is a bigger one introducing a new feature - multi-language support! 
As an added bonus, syntax highlighting for regular expressions has been restored.
The translation might not line up with qBittorrent itself as I think it would be against its license to straight up copy it (GPLv3 for qb, MIT for QBC) so I translated it to Dutch myself.

## New
* Main menu option to select the preferred language

## Tweaks
* Some typos have been fixed, in some places the grammar has been improved

## Bugs squashed
* Syntax highlighting functionality has been restored
* "Open location" for torrent in context menu fixed (addresses issue #6)
* Pieces in torrent info view now showing properly (was missing the size of pieces)
* Column configuration of the Torrents view should be customizable again (which columns were supposed to be shown/hidden didn't get saved properly, might have affect other settings as well).


## Code changes
* Pretty much all .AXAML files have been updated to use the multi language support
  * As did some ViewModels
* TorrentInfoViewModel now correctly uses the 'forced' Prefix [F] for all options
* Simplified MainWindow graph overlay layout and allowed it to better scale with "Save" button text
* Where previously text was inserted into the element itself the attribute is used instead now (translation strings don't work otherwise)

## What's next
TBD - Might look into adding an auto updating feature.