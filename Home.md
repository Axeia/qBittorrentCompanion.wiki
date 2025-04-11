Currently I'm working on prepping for a big update.

A lot of contextmenus have been added since the last 'release' and the UI has been overhauled. 
I have opted to deviate more from the way the WebUI and qBittorrent look. 
The main tabs have now been moved to the titlebar of the window. This freed up a ton of space and allowed for a much more streamlined look. As a bonus it also allowed me to split up the code a bit more, it was a big change that also broke a couple of things that I think have been restored in the latest commits.
The other major change is the addition of a plugin system to easily create CSS Rules for automated downloading, it's integrated everywhere and should proof itself very useful. I mostly got tired of writing regular expressions which in its own is something not everyone can do so by automating it through plugins I made it easier for myself and perhaps open up possibilities for others, as an added bonus they're syntax highlighted!

Once I feel like things are somewhat functional I'll create another release and work on other features. Likely to be:
* Restricting the fields in the settings window to make it much harder to put in erroneous data. 
* Add a log view of sorts to observe which requests are coming in/going out.
* Overhaul the way the UI is colored, the way it's done through the fluent theme doesn't quite grand me the control I sometimes wanted.
* Figure out if the search plugins from qBittorrent (they're python) can be added to qBittorrentCompanion to allow for local searches, which should be a lot faster.
After that, who knows. It might be time to start calling it beta rather than Alpha at that point.
