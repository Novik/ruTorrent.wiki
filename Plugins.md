# Plugins

ruTorrent is designed with a robust plugin system. The reason for this is to allow users to customize the behavior of the WebUI, and exlude the parts they do not need.

Every plugin has his own directory inside `ruTorrent/plugins`.

**Attention!** Please install only those plugins you really need. The more plugins are installed - the longer load of the ruTorrent interface.

*(note: many plugins will require a commandline php installation to be set in `ruTorrent/conf/config.php` (or `ruTorrent/conf/users/USERNAME/config.php`).  Please check your distro for how to install.)*

## Uninstallation

Three cases are exists:

 1. Remove plugins directory with all its contents. Or
 2. [Mark plugin as not loaded](Config#pluginsini) in the file `conf/plugins.ini`. Or
 3. Mark plugin as not loaded on the ruTorrent interface (check context menu on the tab 'Plugins'). This way may be unavailable for some plugins.

**Attention!** If you select points 1 or 2, don't forget to restart rtorrent after this.

## Configuration

With [multiusers configuration](Config#multiuser-and-singleuser-configuration) you have ability to configure every plugin for every user separately. 
For that you must create directory `ruTorrent/conf/users/USERNAME/plugins/plugin-name`, 
copy to it file of plugins configuration - `conf.php` - and corret this file. 
Here `USERNAME` is users login, `plugin-name` - name of plugin.

For example, you have two users - `dick` and `tom`, and each of them want to use concrete utility for torrent creation in the plugin [Create](PluginCreate). 
For that you can make something like

```
mkdir -p /var/www/ruTorrent/conf/users/tom/plugins/create
mkdir -p /var/www/ruTorrent/conf/users/dick/plugins/create
cp /var/www/ruTorrent/plugins/create/conf.php /var/www/ruTorrent/conf/users/tom/plugins/create
cp /var/www/ruTorrent/plugins/create/conf.php /var/www/ruTorrent/conf/users/dick/plugins/create
```

after that don't forget to change value of variable `$useExternal` inside `tom/plugins/create/conf.php` and `dick/plugins/create/conf.php`.

## Starting plugins with rtorrent

Plugins will load when the webui is opened. If you have plugins which need to poll for data (like rss or scheduler) you may wish to have them start when rtorrent starts, regardless of whether or not the webui has been loaded.
All plugins can be brought up with a single .rtorrent.rc command.  Be sure to edit this command for:
 * php path *Your path may be different*
 * ruTorrent location *ruTorrent may be installed in a different location on your system*
 * webusername *you may or may not be using web authentication, if you aren't, remove the username entirely, if you are, edit it accordingly*

(the following is for user tom with ruTorrent installed at `/var/www/ruTorrent`)

rtorrent version 0.9+:
```
execute2 = {sh,-c,/usr/bin/php /var/www/ruTorrent/php/initplugins.php tom &}
```
or for older rtorrent version:
```
execute = {sh,-c,/usr/bin/php /var/www/ruTorrent/php/initplugins.php tom &}
```

## Currently there are the following plugins:
 * [_cloudflare](Plugin_cloudflare) - this plugin provides cloudflare scraping for websites protected by the DDOS protection service.
 * [_getdir](Plugin_getdir) - this plugin helps ruTorrent find and render directories.
 * [_noty](Plugin_noty) - this plugin provides the notification functionality for other plugins.
 * [_noty2](Plugin_noty2) - replacement for _noty using the Web Notifications API instead of the jQuery plugin noty.
 * [_task](Plugin_task) - this plugin provides the possibility of running various scripts on the host system.
 * [AutoTools](PluginAutotools) -  realizes some automation functions (autolabel, automove).
 * [Check_Port](PluginCheckPort) - adds an incoming port status indicator to the bottom bar.
 * [Chunks](PluginChunks) - this plugin shows info on torrent pieces (which pieces have downloaded).
 * [Cookies](PluginCookies) - allows to define a set of cookies for trackers which use such method of authorization.
 * [Cpuload](PluginCpuload) - shows cpu loading on the bottom bar in an easy to read fashion.
 * [Сreate](PluginCreate) - adds the command of new torrent creation.
 * [Data](PluginData) - this plugin adds an http download option to the "files" tab and torrent menu.
 * [DataDir](PluginDataDir) - allows to change the torrent's data directory.
 * [DiskSpace](PluginDiskspace) - shows remaining space on the bottom bar in an easy to read fashion.
 * [Edit](PluginEdit) - allows to edit the trackers list of the existing torrent.
 * [EraseData](PluginErasedata) - adds "Delete with the data" to the right click context menu.
 * [ExtRatio](PluginExtRatio) - this plugin extends the functionality of the ratio plugin.
 * [ExtSearch](PluginExtsearch) - adds an internal search function to many popular public and private sites
 * [Feeds](PluginFeeds) - this plugin is intended for making RSS feeds with information of torrents.
 * [FileDrop](PluginFileDrop) - allows users to drag multiple torrents from desktop to the browser.
 * [GeoIP](PluginGeoIP) - shows country name and flag for connected peers.
 * [History](PluginHistory) - this plugin is designed to log a history of torrents.
 * [HTTPRPC](PluginHTTPRPC) - similar to [RPC](PluginRPC) but with low bandwidth use in mind.
 * [IPad](PluginIPad) - allows ruTorrent to work properly on iPad-like devices.
 * [LoginMgr](PluginLoginMgr) - this plugin is used for sites where cookies fail, to help support [RSS](PluginRSS) and [ExtSearch](PluginExtsearch)
 * [LookAt](PluginLookAt) - allows to search for torrent name in external sources.
 * [Mediainfo](PluginMediainfo) - this plugin is intended to display media file information.
 * [Mobile](PluginMobile) - This plugin provides a mobile version of ruTorrent.
 * [Ratio](PluginRatio) - allows to set different ratio limitations for groups of torrents.
 * [Retrackers](PluginRetrackers) - automatically adds defined re-trackers for newly added torrents.
 * [RPC](PluginRPC) - a plugin for linking rtorrent and a web server. (Replacement for mod_scgi).
 * [RSS](PluginRSS) - realizes operations with RSS-feeds.
 * [RSSURLRewrite](PluginRSSURLRewrite) - this plugin is used to rewrite http links for rss using regular expressions.
 * [Rutracker_check](PluginRutracker_check) - checks the rutracker.org tracker for updated/deleted torrents.
 * [Scheduler](PluginScheduler) - allows to change speed limitations of downloads/uploads depending on hour of the day and day of the week.
 * [Screenshots](PluginScreenshots) - this plugin is intended to show screenshots from video files.
 * [SeedingTime](PluginSeedingtime) - adds the column with the torrent's finishing time to torrents list.
 * [Show_peers_like_wtorrent](PluginShow_peers_like_wtorrent) - changes the format of values in "Seeds" and "Peers" columns of the torrents list.
 * [Source](PluginSource) - this plugin lets you download the .torrent file.
 * [Spectrogram](PluginSpectrogram) - This plugin is intended to show spectrogram of audio files.
 * [Theme](PluginTheme) - adds several themes and the ability to choose which one to use from the settings menu.
 * [Throttle](PluginThrottle) - allows to set different speed limitations for groups of torrents.
 * [TrackLabels](PluginTracklabels) - adds a set of automatically generated by trackers' names labels onto categories pane.
 * [Trafic](PluginTrafic) - adds a subsystem of the traffic counting.
 * [Unpack](PluginUnpack) - unpack downloaded torrents.
 * [UploadETA](PluginUploadETA) - Add upload target and ETA columns to torrent list.
 * [XMPP](PluginXMPP) - send notification through xmpp about finished downloads.

## 3rd Party Plugins
 * [Autodl-irssi](PluginAutodlirssi) - irc bot for auto downloading
 * [Chat](PluginChat) - plugin adds a chatbox
 * [GeoIP2](PluginGeoIP2) - shows country name and flag for connected peers, using the GeoIP2 databases
 * [HostName](PluginHostname) - plugin which show host column for peers
 * [InstantSearch](PluginInstantSearch) - plugin allows you to search for running torrents, displaying results instantly
 * [Logoff](PluginLogoff) - plugin allows you to switch users or logoff
 * [NFO](PluginNFO)  - plugin for displaying the content of the .nfo file
 * [Pause](PluginPause) - plugin to pause the ui
 * [rutorrentMobile](https://github.com/xombiemp/rutorrentMobile) - ruTorrent for mobile devices (archived)
 * [tadd-labels](PluginTaddLabel) - plugin which makes labeling torrents easier
 * [toggle_details_button](https://github.com/Micdu70/plugin-toggle_details_button-ruTorrent) - plugin which adds a button to toggle details (next to "General" tab) (archived)
 * [File Manager](https://github.com/nelu/rutorrent-filemanager) - shell file management from the web UI
 * [MediaStream](https://github.com/nelu/rutorrent-filemanager-media) - media features for the File Manager plugin
 * [FileUpload](https://github.com/nelu/rutorrent-thirdparty-plugins/tree/stable/fileupload) - upload files from the web UI
 * [FileShare](https://github.com/nelu/rutorrent-filemanager-share) - file sharing for the File Manager plugin
 * [for_rsync](https://github.com/InAnimaTe/for_rsync) - adds a menu entry to symlink a torrent's data into another directory
 * [sync](https://github.com/ArthurJam/ruTorrent-plugin-sync) - synchronize files remotely from the web UI
 * [rutorrent multi-user login](https://github.com/katlogic/rutorrent-login) - HTTP cookie based login for multi-user setups
 * [TagShift](https://github.com/sh4rkt3ch/TagShift) - rule-based labelling, moving and linking of torrents by tags, with a built-in scheduler
