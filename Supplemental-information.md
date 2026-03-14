I'll try to explain why certain things were done the way they are.

<dl>
<dt>Why C#?</dt>
<dd>I wanted QBC to be a desktop app and I am (or was at least) about equally knowledgeable in C#, Python and Java. The syntax/UI options of C# appealed the most to me</dd>

<dt>Why Avalonia?</dt>
<dd>I wanted QBC to be a cross platform app. Windows and Linux and preferably Android as well. From having fiddled with Avalonia a while ago I knew it supported these platforms. I'm also a fan of Avalonia lending itself well to MVVM structuring of the code.
It was basically between C#+Avalonia or Python+Qt</dd>

<dt>Why isn't the UI more in line with qBittorrent itself</dt>
<dd>Some of it is due to Avalonia (UI and more framework) I used and Qt (the UI and more framework) qBittorrent uses just naturally leading to some small difference.</dd>
<dd><dl>
  <dt>RSS Feeds & RSS Rules</dt>
  <dd>I never liked how RSS Rules were in a disruptive separate window so I made them separate tabs instead. Initially sub-tabs, later on main tabs.</dd>
  <dd>RSS Rules has always felt cramped to me. It's hard to imagine anyone needing so many rules visible at once that the selection for them needs an entire column. So my solution was to reduce it to two columns and have it look similar to the Transfers view (when the sidebar there is enabled) </dd>
</dl></dd>
<dd><dl>
  <dt>Search</dt>
  <dd>The search was initially almost a carbon copy of qBittorrent itself. However now that all other tabs had a sidebar / list on the right type of look search was the odd one out. So I moved both search and filter options to the left sidebar for a more consistent look. This also scales nicer on lower resolution screens</dd>
</dl></dd>

<dt>Why not use the same icons?</dt>
<dd>Because FluentIcons.Avalonia is easy to use and free. And I prefer UIs that use few colors</dd>

<dt>qbittorrent-net-client and ViewModel naming differences</dt>
<dd>Differences between qbittorrent-net-client and the viewmodel code are due to me initially having overlooked qbittorrent-net-client. I had written my own wrapper to access the Web API - some of the naming from it carried over to the current ViewModels</dd>

<dt>Why are RSS rule plugins written in C# but search plugins in python?</dt>
<dd>The Search plugins reuse qBittorrent's own plugins and system (Python must've been chosen for ease of use and its ability to integrate with other languages easily).
Resource usage is of less concern due to infrequent use that is limited to the Search tab</dd>
<dd>I got to make a clean start here not trying to integrate an already existing system. Since QBC is written in C# the most efficient and straight forward way to add plugins would be to use C# as well so that's what ended up happening. It should also come at much lower overhead compared to python and since the code for rules is run far more frequently that's a nice bonus.</dd> 

<dt>Dual licensing</dt>
<dd>The nova3 folder is used by qBittorrent Companion but its contents is straight from the qBittorrent project itself.
I would have preferred to avoid mixed licensing but qBittorrent is released under the GPL3v+ License whilst QBC falls under the more permissible MIT license.</dd>
<dd>Note: The interaction between qBittorrent Companion and qBittorrent's plugins in 'local' search mode is developed based upon freely available documentation to avoid being a derivative work thus avoiding potential license conflicts</dd>

<dt>Was AI used to write this app?</dt>
<dd>There's some code generation done using mostly Claude (it seems to have a much better understanding of Avalonia compared to other options). Mostly the linegraph and roselyn code - although the bulk of it is from my own effort.</dd>
<dd>Co-pilot, ChatGPT and Gemini were mostly used for answering questions and in a pair programming context with the AI taking on almost exclusively the observer role (on request)</dd>

<dt>Why does the line graph not resemble the one in qBittorrent itself?</dt>
<dd>It's fairly basic in comparison to qBittorrents in functionality, I did not realize qBittorrent had one at all when I wrote it (I thought I had a unique idea). I almost exclusively used the WebUI for years which lacks the feature and had me overlook it</dd>
<dd>It's a completely custom somewhat hastily written component and thus isn't that feature rich. I initially did try scottplot but didn't like the result and the amount of configuration code it took. I might still change it to a proper charting library, <a href="https://github.com/beto-rodriguez/LiveCharts2">LiveCharts2</a> seems promising</dd>

<dt>Why do certain terms differ in the translations from qBittorrent itself?</dt>
<dd>I think straight up copy/pasting qBittorrents translations would cause licensing issues, just reading them myself and re-using where applicable could be argued as reverse engineering to some degree but still I'd rather avoid any situation where licensing could become an issue so I did the translation independently myself. Since QBC adds its own feature set on top of qBittorrent anyhow and sometimes just simply differs in the presentation of things at least some translating myself was impossible in the first place, doing all of it isn't a huge amount of extra work.</dd>

<dt>Why not use Velopacks stand alone option?</dt>
<dd>Although quite possible, my build script (release.ps1) strips it out for basically these reasons:
<ul>
<li>I'd like to keep the stand alone version as similar to the versions up till now (as those are standalone) - velopacks standalone build would function the same but might change the file layout</li>
<li>Velopack doesn't handle Linux, so I'd still have to do that myself. If I already have to create an updater for Linux then doing the same for windows is minimal effort (basically just need a bash script instead of a powershell script and make sure I call the right one on the right platform)</li>
<li>Although I could do both (have a 'classic' standalone and Velopacks) that might confuse users and make file uploads take longer as there's another file to upload</li>
</ul>
</dd>

<dt>Why no Microsoft Store support</dt>
<dd>Money - a small one time fee ($19) is required (which I'd rather spend on a meal)</dd>
<dd>The Microsoft Store supposedly isn't very fond of applications with updaters in them and wants to take care of that, that would mean having to make yet another build</dd>
<dd>Support for [winget](https://github.com/microsoft/winget-pkgs/) already takes care of my main reason I considered MS store support in the first place - centralized update support</dd>
</dl>

*Hopefully that clears some things up. If you're puzzled by something else it might be because this is my first attempt at a real desktop application - so I wouldn't be surprised if I made some questionable decisions*