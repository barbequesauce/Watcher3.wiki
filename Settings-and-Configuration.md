The following is a quick overview of settings available for Watcher.

A config file is automatically generated if a config file is not found in the default directory or a user-supplied external directory. Should you wish to reset your config to the default settings, simply delete your `config.cfg` file and restart Watcher.

The default settings file is `watcher/config.cfg`. The config is stored as a JSON object and can be easily modified manually if necessary.

Settings are separated into several categories as found in the `Settings` menu.

* [Server](#server)
* [Search](#search)
* [Quality](#quality)
* [Categories](#categories)
* [Indexers](#indexers)
* [Downloader](#downloader)
* [Post Processing](#postprocessing)
* [Plugins](#plugins)

# Server
Server settings affect the way Watcher interacts with you and the outside world.

##### Host
The ip address Watcher will be served on. This should typically be `localhost` or `0.0.0.0`.

##### Port
The port on which Watcher will listen for connections. This may need to be changed to avoid conflicts with other applications or to work with a reverse-proxy setup. The default port is `9090`.

##### Custom Webroot
The URL path at which Watcher will be served. This is neccesary for use with reverse-proxies, but can be ignored otherwise. This path will be appended to the Watcher address. For example, `/watcher` will cause Watcher to serve the Web UI at `localhost:9090/watcher`.

##### API Key
Key required for access from other applications. This key is used for post-processing and api requests, as well as other 3rd-party tools. The API key can be set to any combination of characters, but it is wise to keep it somewhat random.

##### Keep [ X ] Days of Logs
How many days of log files to keep. Watcher rotates the log file every day and this setting allows several days worth of log files to accumulate before being removed. The default value is `3` days.



### Security

##### Password Protect Web UI
Require a username and password to access the Web UI. Enabling this is critical when hosting behind a reverse-proxy with DDNS.

##### User & Password
Username and password to require when logging in. This can be as simple or complicated as you would like, but keep in mind good password practices.

##### SSL Cert & Key
Path to a SSL certificate and key file. Enables the Watcher server to host via HTTPS. When a cert and key are provided the server will *only* server through https and must be accessed through `https://address:port`.
Combining this with port-forwarding through your router allows remote access to Watcher without a reverse proxy.

##### Verify Remote SSL Certificates
Check for SSL cert validity when making http requests. This may need to be disabled when connecting to an indexer consolidator such as NZBHydra over HTTPS or if your device does not have a working SSL module (ie certain QNap models). It is suggested to leave this `enabled` unless disabling is neccesary.

### Interface

##### Theme
The CSS theme to use for the Web UI.

##### Open Browser
Opens the default browser when starting Watcher and displays the Web UI.

### Updates

##### Automatically Check for Updates
Enabled the scheduler to automatically check GitHub for updates to Watcher.

##### Update Check Frequency
Hours between update checks. The minimum allowed interval is 4 hours, but 24 hours is the recommended minimum frequency.

##### Install Updates
Automatically install updates when found. If disabled a notification will be displayed in the Web UI.

##### Git Binary Path
Absolute path to `git` binary. Only necessary if you have installed via git and the command `git` cannot be resolved by your OS.


### Proxy

##### Enable Proxy
Use a proxy when connecting to indexers. This *only* affects indexer connections and does not proxy connections to other services (ie IMDB, Trakt).

##### Proxy Protocol
The protocal your proxy uses. Either HTTP(s), Socks4, or Socks5.

##### Address
The address of your proxy service. When using a HTTP(s) proxy you must include the `https://` with your address. When using a SOCKS proxy simply the IP address is required.

##### Port
Port through which your proxy connects.

##### User Name & Password
User name and password required by your proxy service. Leave blank if no login is required.

##### Whitelist
Addresses that do not get sent through the proxy service. This may be neccesary for applications such as NZBHydra or Cardigann.



# Search
Search settings affect the way Watcher adds movies to your library and finds releases on indexers.

##### Search Immediately
Perform a search immediately after adding a movie. This bypasses the wait until the next scheduled search.

##### Grab Best Release
Automatically send the highest-scoring release to your download client. If this is disabled you will be able to pick which release to download by viewing the movie's status on the `library/status` page.

##### PreDB Check
Check PreDB.me for verified releases before searching indexers. This may help lower the chance of a fake upload or mislabelled release download. May need to be disabled when downloading non-English releases.


##### Sync RSS Every [ X ] Minutes
How often to perform a search for movies. When a movie is first available Watcher performs a backlog search on every indexer. After the back catalog has been searched Watcher will parse the indexer's RSS feed for additional releases.

The default value is `120` minutes and the minimum value is 15 minutes. Keep in mind any restrictions from your indexers when modifying this setting. The Watcher team will not be responsible for account suspension or termination if you abuse your indexers.


##### Wait [ X ] Days to Grab
After releases are found, wait additional days to see if a better-scoring release is found. Set to `0` if you would like releases to be grabbed immediately.

##### Skip Wait if Movie is Older than [ X ] Weeks
Immediately grab releases for movies older than the specified time, ignoring the previous setting. Uses the Theatrical Release Date. The default value is `26` weeks.

##### Keep Searching [X] Days for Best Release
After a movie has finished downloading (remember to set up post-processing), search for additional days for a higher-scoring release.

##### Re-Grabbed Releases Must Score [X] Points Higher
When the previous setting is enabled, new releases must score additional points than the first download to be re-downloaded. Check the Quality section of this page for an overview of the scoring process. The default value is `50` points.

##### Torrents Must Have [X] Seeds
Any releases with fewer than the specified number of seeds will be ignored. It is suggested to keep this at a fairly low number as new releases tend to be heavily seeded and this will mostly affect older releases. The default value is `1`.

##### Add [X] Points to Freeleech Torrents
When using a ratio-tracked private indexer through Cardigann or Jackett additional points are added to freeleech torrents. This will only apply extra points to a 100% free download torrent. In addition, a tag is added to any freeleech releases in the movie's info page. The default setting is `10` points.

#### Usenet Server Retention
Days of retention provided by your Usenet provider. Any NZBs found older than the specified days will be ignored.

### Watchlists

##### Sync IMDB Watchlists Every [X] Minutes
Frequency in minutes with which to sync IMDB watchlists.

##### IMDB Watchlist URLs
URLs of IMDB watchlists to sync. Multiple lists may be submitted and must be separated with commas.
For additional information with Watchlists see the Syncing Watchlists page of the wiki.

##### Sync Popular Movies Every Day At  
Time of day at which to sync Steven Lu's [Popular Movies](https://github.com/sjlu/popular-movies) list graciously provided for the community.

##### Sync Trakt Lists Every [X] Minutes
Frequency in minutes with which to sync Trakt lists.

##### Max Movies Per List
Maximum number of movies to sync per list.

##### Minimum Score
Require a minimum user score (1-10) for movies to be added to your library. 

##### Trakt Lists
Select from [Trakt's lists](https://trakt.tv/movies/) to automatically add to your library.

# Quality
Quality settings affect how releases are filtered and scored. Multiple Quality Profiles may be created and applied to any movie.

### Profiles
The Default profile is used when adding a movie through a Watchlist or an API request were a quality profile is not specified. This profile cannot be removed, but can be configured the same as additional custom profiles. All additional profiles must have a unique name.

When a movie's Quality Profile is changed the backlog search status is reset and the movie will recieve a full backlog search during the next search schedule. See the Search section of this page for more information.

##### Sources
Enable any sources you find acceptable for the profile. Drag to set priority, with the highest-scoring source at the top of the list.

If a source is not enabled it will be completely ignored.

Scoring is applied starting from the lowest-priority source. The source at the bottom of the list will recive `40` points, the second-to-last will recieve `80` points, and so on. While writing this, 14 sources are available, therefore the top-priority source will recieve `560` points.

##### Filters
Filters are applied to the release's title. Releases will be ignored or scored based on the Filters settings.

You may provide individual groups or single words. Groups must be expressed as words joined by ampersands: `this&is&a&group`. Single words and group must be separated by commas: `word1,this&is&a&group,word2`. All filters are case-insensitive. The order of words in word groups does not have any effect.

In addition to filters applied to Quality Profiles, filters may be applied to individual movies. To apply, navigate to `/status` and open a movie's status. Click the `+` next to `Options` to open the advanced settings where you may add filters that will apply to this movie alone. This will not override the filters in the movie's Quality Profile, but rather adds to the existing filters.

All examples will reference the release name `Night.of.the.Living.Dead.1968.1080P.Blu-Ray.DTS.German.ReleaseGroup`

###### Required Words
A release's title must include any one of these words or word groups.

Using `DTS&ReleaseGroup,French`, the example will be kept for containing the word group `DTS&ReleaseGroup`.

Using `DTS&OtherReleaseGroup,French`, the example will be removed for not containing any word group or single word.

###### Preferred Words
A release containing these words or word groups will recieve an additional `10` points per match.

Using `DTS&ReleaseGroup,French`, the example will recieve `10` points for containing the word group `DTS&ReleaseGroup`.

Using `DTS&ReleaseGroup,German`, the example will recieve `20` points for containing the word group `DTS&ReleaseGroup` and word `German`.

Adding a word multiple times will allow for multiple score increases. For example, using `dts,dts,dts` will add an additional `30` points to the release. This can be used to make certain `Preferred Words` worth more than others.

###### Ignored Words
A release containing these words or word groups will be ignored.

Using `DTS&ReleaseGroup,French`, the example will be ignored containing the word group `DTS&ReleaseGroup`.

Using `DTS&OtherReleaseGroup,French`, the example will *not* be removed because it does not contain any word or word group. While it does contain `DTS`, it must also contain `OtherReleaseGroup` to match the word group.

##### Misc
Miscellanous settings that do not fit elsewhere.

###### Score and filter release titles
Watcher performs a [fuzzy match](https://github.com/seatgeek/fuzzywuzzy) of the release title to check if it is a close approximation of the movie's title or alternate titles. Disabling this may result in incorrect matches and downloads, but may be neccesary for non-English users.

###### Prefer smaller file sizes
Download size does not affect a release's score. By default, Watcher prefers larger releases when there are multiple releases with identical scores. Enabling this will not affect scoring or filtering, but will sort releases by ascending size.

### Sources
Specificy an acceptable size-range for each release source. A release that is outside of its source's size range will be ignored. This is particularly useful for filtering out fake releases that are small, or unwanted 3D releases that are large. All sizes are in MegaBytes.

### Aliases
Synonyms to use when parsing a source from a release's title. When determining the source media for a release, Watcher references these aliases to find a match. Any match found will assign that source to the release. Submit multiple aliases separated by commas: `bluray,blu-ray,blueray`. All aliases are case-insensitve.

# Categories

With categories you can create different collections, with their own path (it accepts same options as [move movies](#move-movies) path in post processing). Same [move method](#move-method) set in Post processing options will be used.

Each category can have own [filters](#filters), which will be append to quality filters when searching for movies releases. They work in the same way and accept same options.

Movies in "Default" category will be moved to path set in post processing options, and won't have any additional filters.

# Indexers
Indexer settings provide Watcher with providers of nzbs and torrents.

## NewzNab Indexers
NZB indexers can be entered using the NewzNab api. Enter the full url (including `https://`) and api key to use an indexer with Watcher. Toggle the checkbox to enable/disable any particular indexer, and test your connection before saving settings. Any number of indexers may be entered.

## TorzNab Indexers
Torrent indexers can be entered using the TorzNab api. Few torrent indexers provide a TorzNab interface, so an proxy application such as Cardigann or Jackett is suggested. Enter the full url (including `https://`) and api key to use an indexer with Watcher. Toggle the checkbox to enable/disable any particular indexer, and test your connection before saving settings. Any number of indexers may be entered.

## Torrent Indexers
Several pre-configured torrent indexers are included with Watcher. To enable, simply enable their checkbox and save your settings.

# Downloader
Downloader settings provider Watcher with a download client to which to send NZBs or torrents.

Indexers will only be searched for releases if a compatible download client is enabled.

## Usenet
When writing this page, NZBGet and Sabnzbd are available usenet download clients. Select your preferred client and complete the provided form. Test your connection before saving settings.

When using Sabnzbd, the full-access api key is required.

## Torrent
When writing this page, Deluge (Daemon), Deluge (Web UI), rTorrent, ruTorrent (via http-rpc plugin), Transmission, and QBittorrent are available torrent download clients. Select your preferred client and complete the provided form. Test your connection before saving settings.

# Postprocessing
Postprocessing allows Watcher to process movie files after a download has completed or failed.

#### Delete Failed Downloads
Removes remaining files from a failed download.

#### Rename Movies
Enable to rename movie files. Enter a renaming pattern to apply to movies. Any invalid characters `["*?<>|]` will be ignored.

Example:
`{title} ({year}) - {videocodec} {audiocodec}` becomes
`Night of the Living Dead (1968) - x264 DTS`

#### Use Periods For Spaces
Replaces all spaces in the renamed file with periods.
`Night of the Living Dead (1968)` becomes `Night.of.the.Living.Dead.(1968)`

#### Move Movies
Enable to relocate movie files. Enter an *absolute* file path to apply to movies. Any invalid characters `["*?<>|]` will be ignored.

`/home/rick_sanchez/movies/{title} ({year})/` becomes
`/home/rick_sanchez/movies/Night of the Living Dead (1968)/`

If directories do not exist they will be created. Confirm that the user running Watcher has write permission to required directories before enabling.

The WebUI will suggest the most popular tags for formatting movie names and file paths, but many more may be available. See the PostProcessing page of this wiki for a complete list.

#### Move Method
Enable Watcher to create hard or symbolic links when moving the movie file.
The options are as follows:

* `Move` : Simply move the movie file to the destination directory.
* `Hardlink` : Create a hardlink for the movie file in the destination directory.
* `Symbolic Link` : Move the movie file to the destination folder and create a symbolic link in the original directory.

Using either `Hardlink` or `Symbolic Link` will prevent Watcher from cleaning up the download directory if `Clean Up Download Dir` is enabled.

Notes:

Hardlinks *must* exist on the same disk partition as the original file.

Symbolic Links can be made across partitions. However, they are not directly available for Windows users. Windows requires specific user permission to create symbolic links. [This post on superuser.com](https://superuser.com/questions/104845/permission-to-make-symbolic-links-in-windows-7) explains how to enable SeSymbolicLink for a given user. Should you choose to enable this you must edit your configuration file manually to enable symbolic links. Under the `Postprocessing` section find the key `movermethod` and assign the value `symboliclink`. You must then restart Watcher.


#### Move Additional File Types
File extensions that will be renamed and moved along with the movie file.
All files will be renamed with the `Rename Movies` settings.

Example:
`/home/rick_sanchez/downloads/Watcher/Night of the Living Dead/subs.srt` becomes
`/home/rick_sanchez/movies/Night of the Living Dead (1968)/Night of the Living Dead (1968) - x264 DTS.srt`

Separate multiple file extensions with commas. Do not include a leading `.` with the extension.

#### Clean Up Download Dir
Delete remaining files after all have been renamed and moved.

#### Replace Illegal Characters With [ X ]
By default, Watcher will ignore all invalid characters `["*?<>|]`. You may instead choose to substitute a valid character.

Example:
`Night of the Living Dead <1968> [x264 DTS].mkv` becomes
`Night of the Living Dead X1968X Xx264 DTSX.mkv`

#### Clean Up Target Dir
When redownloading a movie, remove all associated files in the target directory. This is neccesary to remove subtitles, allowing new subtitles to be downloaded by your media center application.

#### Use Recycle Bin Folder
Move replaced file when redownloading rather than delete.

#### Recycle Bin Directory
Directory to move recycled file to. Enter an *absolute* file path. If a file exists in the Recycle Bin Directory with the same name as a file being recycled, the old file will be overwritten.

## Directory Scanner
Watcher can periodically scan a directory for movies to process. Movies will be processed the same as any post-processing request, including renaming, moving, recycling, etc.

The scanner will find both movie files and folders. Each file or subdirectory is treated as a single movie.

This is a **good** directory structure:
```
|directory_to_scan/
|   |-Movie_File.mkv
|   |-Movie_File_2.mkv
|   |-Movie_Directory/
|       |-Movie_File.mkv
|   |-Movie_Directory_2/
|       |-Movie_File.mkv
```

This is a **bad** directory structure:
```
|directory_to_scan/
|   |-Movie_File.mkv
|   |-Movie_File_2.mkv
|   |-Movie_Directory/
|       |-Movie_File.mkv
|       |-Movie_File_2.mkv
```

#### Enable Scanner
Turns the scanner on and allows Watcher to find movies to process.

#### Scan Directory
Absolute path to the directory to be scanned. This directory does not need to exist, but errors will be found in your log if it does not.

#### Scan Frequency
Time in *minutes* to wait between directory scans.

#### Only Process New Files
When enabled, only files added since the last scan will be processed. This should remain disabled unless you have `Move Movies` disabled under `Postprocessing`. 

## Remote Mapping
Remote mapping allows Watcher to resolve file paths from a different device. See the Remote Mapping page of this wiki for a thorough explanation.

Enter *absolute* file paths in both fields.

# Plugins
Plugins allows Watcher to execute additional scripts with certain events.

See the Plugins page of this wiki for a complete explanation.

Plugins may be enabled/disabled as you see fit. Set the order of execution by dragging and dropping plugins. Certain plugins may require additional information -- click the Settings cog to open a settings dialog for the plugin.

#### Added
These plugins are executed when a movie is added to the library.

#### Snatched
These plugins are executed when a release is submitted to your download client.

#### Finished
These plugins are executed when postprocessing has completed.

