* ### [6.3.6 - Released 10/25/2022](https://github.com/whitesoup12/remote-falcon-plugin/pull/61)
  * Added a new parameter to allow adjusting the extra wait time. The extra time may have been a culprit in the crashes, so recommended this be kept at zero, but allowing it to be changed.
  * Checks to ensure the request fetch time stays between 1 and 5 (defaulting to 3) and additional wait time is below 5.
* ### [6.3.5 - Released 10/25/2022](https://github.com/whitesoup12/remote-falcon-plugin/pull/60)
  * Added the ability to choose which version of the script is used. The plugin version remains the same, but the underlying script used to retrieve and queue requests is downgraded/upgraded to the specified version. This has been added as a way to choose a version in case something is not working on the latest. It is advised to use the latest, so only change if you know what you're in for!
* ### [6.3.4 - Released 10/24/2022](https://github.com/whitesoup12/remote-falcon-plugin/pull/59)
  * Added null checks for conditions where a sequence is scheduled. Plugin attempts to get the sequences from the current playing playlist, but if the current playing item is a sequence, it would throw some null errors.
  * Added logging if/when FPPD stops. This is to better diagnose issues by being able to correlate FPPD stoppage to events in the FPPD log file.
* ### [6.3.3 - Released 09/23/2022](https://github.com/whitesoup12/remote-falcon-plugin/pull/58)
  * Updated permissions on the FPP scripts (post install, post start, etc.) to fix the reboot flag after installing the plugin.
* ### [6.3.2 - Released 09/06/2022](https://github.com/whitesoup12/remote-falcon-plugin/pull/55)
  * Added some extra sleep time after queueing a requested sequence to prevent a race condition where the next request/vote was falling off. Wait time is the request fetch time value plus 3 seconds.
  * Updated logging with the sleep times and more specific logs to the plugin setup.
* ### [6.3.1 - Released 09/05/2022](https://github.com/whitesoup12/remote-falcon-plugin/pull/54)
  * Updated the interrupt schedule logic to check the current playing sequence instead of sleeping for the length of the requested sequence. Previously, if the sequence was, for example, 120 seconds, the plugin would sleep for 120 seconds to prevent the request from getting interrupted. Now, instead of sleeping, the plugin just checks what playlist is currently playing. If it's the remote playlist, it will not get interrupted. Any other playlist will be interrupted with a request/vote.
* ### [6.3.0 - Released 07/09/2022](https://github.com/whitesoup12/remote-falcon-plugin/pull/53)
  * Fixed the Remote Playlist link on the plugin page.