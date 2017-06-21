The following is a quick overview of settings available for Watcher.

The default settings file is `watcher/config.cfg`. The config is stored as a JSON object and can be easily modified manually if necessary.

Settings are separated into several categories as found in the `Settings` menu.

## Server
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

##### Verify SSL Certificates
Check for SSL cert validity when making http requests. This may need to be disabled when connecting to an indexer consolidator such as NZBHydra over HTTPS or if your device does not have a working SSL module (ie certain QNap models). It is suggested to leave this `enabled` unless disabling is neccesary.

### Interface

##### Theme
The CSS theme to use for the Web UI.

##### Open Browser
Opens the default browser when starting Watcher and displays the Web UI.

##### Password Protect Web UI
Require a username and password to access the Web UI. Enabling this is critical when hosting behind a reverse-proxy with DDNS.

##### User & Password
Username and password to require when logging in. This can be as simple or complicated as you would like, but keep in mind good password practices.

### Updates

##### Automatically Check for Updates
Enabled the scheduler to automatically check GitHub for updates to Watcher.

##### Update Check Frequency
Hours between update checks. The minimum allowed interval is 4 hours, but 24 hours is the recommended minimum frequency.

##### Install Updates
Automatically install updates when found. If disabled a notification will be displayed in the Web UI.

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



