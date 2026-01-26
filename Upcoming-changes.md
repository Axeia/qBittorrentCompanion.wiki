This page is used as a staging ground for future patch notes accompanying the next release. 

Features listed here are likely to be (possibly partially) finished in the most recent code base but aren't in any release yet. 

--

Login & connection improvements
This updates prevents hard crashes when network issues occur and QBC now handles them more gracefully. I'll probably revisit this again at some point but for now a lot improvements have been made in how they're handled 'under the hood'. How they're presented back to you (the user) can stand with further improvements.
The login window also got various improvements and now supports connecting to domains and HTTPS urls. That's it for the main points, various other little tweaks have been made as well.

## New
* **Login window**
  * Now supports HTTPS (untested, but I think there's a fair chance it 'just works')
  * Now supports domain names (previously only IP addresses)
* Left clicking the tray icon will now minimize to tray and/or restore the window
* **Connection hardened**
  * QBC should now handle disconnects more gracefully and automatically reconnect even if the login details aren't saved (the cookie is reused as long as it's valid)

## Tweaks
* **Login Window**
  * Errors now show up on their own line rather than just below the input field
    * Prevents misalignment of labels, increases space and the readability of the error
  * Reformatted to be more space efficient
  * Added various icons & tool tips
* Statusbar now contains an icon to reflect the connection status towards the qBittorrent host
* **Transfers tab**
  * filter torrents clear button now gets disabled if there's no text to clear


## Bugs squashed

## Code changes
* Many changes in QBittorrentService mainly

## What's next
I noticed some suggestions for improvements have been filed (#5, #6) and I might as well cater towards the early adopters :)