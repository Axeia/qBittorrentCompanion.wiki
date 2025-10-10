I use this page to prepare the patch notes to accompany the next release. 

Features listed here are likely to be (possibly partially) finished if you were to compile the source yourself but aren't part of the latest release just yet.

# New version
Goals for this version:
1) Getting the install size down and reducing the amount of files in a release*
2) Restyling the local settings window to be more in line with remote preferences
3) Adding support for monitoring a folder for .torrent files to be automatically added
4) Redesigning the logo and logo customization section
5) Cleaning up the code base, I try to stick to the usual mantras like <abbr title="Don't repeat yourself">DRY</abbr>, <abbr title="Keep it simple stupid">KISS</abbr>, separation of concerns, [early exits](https://dev.to/dkthelearner/embracing-early-exits-refactoring-concepts-in-programming-with-real-world-examples-3406) etc etc. They don't make for exciting reading as to you (presumably end-user) it changes little. Some minor performance improvements might have come out of it but I didn't benchmark and would expect it to be negligible.

The previous logo was largely the same as qBittorrent, but as an SVG with slightly different colors and a C-shape added to it. The new one is still very much inspired by it, but much less of a replication. I hope everyone likes it - if not, overwriting a .ico file and restarting the app should work (I won't be offended!).
For those that do like the logo but not the colors, the good news is that I went ham on the logo customization section! In fact the logo color customization is the main feature of this release. 
I have iterated on the UI for it many times before coming up with something that 
1) looks good (in my opinion), 
2) Fits a lot of information without feeling cluttered

* *I didn't realize there was a 'release' folder inside the release folder - so a big part of this this turned out to be easier than I thought. My apologies for wasting everyone's precious bandwidth before.*

## New
* **Brand new icon**<br/>
  * More distinct from qBittorrent's icon. I don't want to give the false impression that QBC is all that closely associated with it or infringe upon any copyright. The new icon was inspired by the old one and by globe stands (the ones with a world map). 
* **Local Settings** <br/> Revamped to look more like `Preferences`, divided up into tabs<br/>
  It's more of an improved version of the preferences look, so it will likely be restyled in the future
  * **Icon customization** 
    * Multiple presets to pick from, including some generated from the accent color of your OS!
    * Icons can be assigned to dark/light mode separately
    * Icon color schemes are exported as a backup
      * Alternatively, you can share them with others by just sending over a tiny .json file
    * Popular preview sizes all visible at the same time</br>
    * Now keeps a change history allowing both undo and redo actions (including <kbd>ctrl+z</kbd> &amp; <kbd>ctrl+y</kbd> hotkey support)
  * Drag and drop(Not sure if this is new or a bug fix)
    * This was supposed to be already working, but it did not and I could not tell from the code how it was supposed to. Regardless, dropping .torrent files on the Transfers tab main data grid should queue them up now.
## Bug fixes
* **Preferences window**
  * Fixed Search bar icon, no longer gets clipped
  * Fixed tab icon spacing
* **Search plugin manager window**
  * Fixed search plugin window not being draggable when clicking on the title bar text 
  * Added missing title bar icon
* **Add/edit Trackers window**
  * Fixed alignment of icon on edit mode button
  * Fixed Close button being vertically over-endowed 
  * Fixed line numbering not lining up with the lines

## Tweaks
* Login window `How to` tab reformatted for a more consistent look
* Transfers tab side bar icon size scaled down
* Titlebar settings icon changed to be vertically aligned better, reduced in sized and outlined rather than filled
* Flag icons for peers are now temporarily cached speeding things up

## Code changes
* ColorTestView updated to show both dark and light mode colors simultaneously (just a reference to see what the fluent theme colors are about in the xaml previewer. This isn't even displayed anywhere to end users)
* Build commands simplified (more is specified in `.csproj`) leading to shorter, simpler commands
* [`Avalonia.Svg.Skia`](https://github.com/wieslawsoltes/Svg.Skia) was added
  * Previously the logo was defined as a .svg for actual usage and .axaml for interactive display. Now the SVG is used for both purposes.
    <br/>Added bonus is that it simplified some of the code.
  * Substantial changes in icon related code (`App.axaml.cs` and `IcoHelper` mainly)
* `IcoHelper` now uses a lot more different sizes (all of the ones [suggested by Microsoft](https://learn.microsoft.com/en-us/windows/apps/design/style/iconography/app-icon-construction#icon-scaling)) and uses a SVG rather than a ViewBox as the source
* Wherever possible rather than using a `ComboBox.ItemTemplate` now `DisplayMemberBinding` is used instead
* LocalSettingsWindow now has a proper view model / and has been divided up into multiple Views (with their own viewmodels)
* **Converters** 
  * **Deleted:**
    * `BittorrentProtocolToBoolConverter`, `BoolToClassConverter`, `BoolToIconConverter`, `ColorToHexConverter`, `DoubleMatchToBoolConverter`, `StringMatchToBoolConverter`, `StringNotEmptyToBoolConverter`<br/> 
      I think most of the Bool converters got replaced by the `Classes.AddThisClassNameIfTrue="{Binding Property}"` and then doing the rest through styles targeting the class. Avalonia provides some String converters itself, no need to re-invent the wheel. 
  * Those that got used in one location got moved to the `Resources` of the relevant control rather than in App.axaml (might benefit memory usage slightly)
  * **Survivors:**
    * The converters that survived this culling got a makeover 
      * Removed unused `using ___` references
      * Addressed warnings
      * Removed empty lines 
      * Added tons of documentation (partially by AI)
* **DataConverter** <br/>
  * Replaced `string[] Sizes` in various places. Just one `enum ByteUnit` in `DataConverter`.
  * Replaced `ParseUnit(string)` functionality with a `public Dictionary<ByteUnit, long>`
  * Replaced `GetMultiplierForUnit` with `Dictionary<ByteUnit, long> Multipliers`
  * Icon related settings branched out to `App.axaml.cs`, it's the first to have access to `avares://` and thus can create logos on startup
* **Other classes** <br/> 
  Lots of classes had to be adjusted to the new `ByteUnit` enum in DataConverter, it's only a small change but affected a dozen or so files.
  * I have been exploring `extensions` , and `record` I didn't quite get how they were supposed to be used before. `SkSvgExtensions`, `XDocumentExtensions` and `ColorExtensions` are new to this release and greatly helped in keeping the icon creation code rather lean looking. ColorProfiles seemed like a great candidate for using a `record` which made writing the undo feature super easy.
* Updated `Avalonia`, `Avalonia.Controls.ColorPicker`, `Avalonia.Controls.DataGrid`, `Avalonia.Diagnostics`, `Avalonia.Fonts.Inter`, `Avalonia.ReactiveUI`, `Avalonia.Themes.Fluent`, `FluentIcons.Avalonia`, `HtmlAgilityPack`, `Newtonsoft.Json`, `Skia.Controls.Avalonia`, `Svg.Controls.Skia.Avalonia`
* AutoPropertyChangedGenerator
  * Updated nugets which resulted in having to make a few changes in the generator files, but this does finally resolve those pesky MutableCollection warnings that have been cluttering up the error/warning list for a while now.
## Other
Normally there's nothing to mention in this section, this time it's one of the the main points. 
The release zip should be about a fifth of its previous size and instead of files in the triple digits it should be in the double digits. Slimmer and sleeker than ever! 

## What's next? 
I have not decided yet. You may notice some new options in the local settings that simply state not implemented. So one or multiple of those might be part of the next release. As is rather obvious I'm going for a windows fluent style in some areas of the application (settings/preferences mainly) and I found an interesting project '[Fluent Avalonia](https://github.com/amwx/FluentAvalonia)' which does it better than I did so QBC might jump on that band wagon which could result in some major visual improvement. 

Avalonia's Telegram channel has been teasing upcoming markdown support. Currently QBC uses a custom hastily written simplified HTML control, if Avalonia allows for similar functionality of its own I'll switch over to that.