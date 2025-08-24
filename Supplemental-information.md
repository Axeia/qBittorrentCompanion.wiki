I'll try to explain why certain things were done the way they are.

<dl>
<dt>qbittorrent-net-client and ViewModel naming differences</dt>
<dd>Differences between qbittorrent-net-client and the viewmodel code are due to me initially having overlooked qbittorrent-net-client. I had written my own wrapper to access the Web API - some of the naming from it carried over to the current ViewModels</dd>

<dt>Why are RSS rule plugins written in C# but search plugins in python?</dt>
<dd>The Search plugins reuse qBittorrent's own plugins and system (Python must've been chosen for ease of use and its ability to integrate with other languages easily).
Resource usage is of less concern due to infrequent use that is limited to the Search tab</dd>
<dd>RSS rule plugins in QBC are written in C#, mainly for efficiency (avoiding overhead) and simplicity - they run frequently (whenever a torrent is selected and in some other cases).</dd> 

<dt>Dual licensing</dt>
<dd>The nova3 folder is used by qBittorrent Companion but its contents is straight from the qBittorrent project itself.
I would have preferred to avoid mixed licensing but qBittorrent is released under the GPL3v+ License whilst QBC falls under the more permissible MIT license.</dd>
<dd>Note: The interaction between qBittorrent Companion and qBittorrent's plugins in 'local' search mode is developed based upon freely available documentation and to avoid being a derivative work and thus avoiding potential license conflicts</dd>

<dt>Why C#?</dt>
<dd>I wanted QBC to be a desktop app and I am (or was at least) about equally knowledgeable in C#, Python and Java. The syntax/UI options of C# appealed the most to me</dd>

<dt>Why Avalonia?</dt>
<dd>I wanted QBC to be a cross platform app. Windows and Linux and preferably Android as well. From having fiddled with Avalonia a while ago I knew it supported these platforms. I'm also a fan of Avalonia lending itself well to MVVM structuring of the code.
It was basically between C#+Avalonia or Python+Qt</dd>

<dt>Was AI used to write this app?</dt>
<dd>There's some code generation done using mostly Claude (it seems to have a much better understanding of Avalonia compared to other options). Mostly the linegraph and roselyn code - although the bulk of it is from my own effort.</dd>
<dd>Co-pilot, ChatGPT and Gemini were mostly used for answering questions and in pair programming context with the AI taking on almost exclusively the observer role(on request)</dd>
</dl>

*Hopefully that clears some things up. If you're puzzled by something else it might be because this is my first attempt at a real desktop application - so I wouldn't be surprised if I made some questionable decisions*