# How to use ruTorrent

## Introduction

This page will serve as a general "how to" for the basic day to day use or ruTorrent.

## Menu Bars

The following is a list of each menu item.  

### Top Menu Bar ![](images/menubar.png)

The top Menu Bar has some quick action buttons.  
These include:
 * ![](images/icon01start.png) Add a torrent
 * ![](images/icon02remove.png) Remove
 * ![](images/icon03play.png) Start
 * ![](images/icon04pause.png) Pause
 * ![](images/icon05stop.png) Stop
 * ![](images/icon06settings.png) Settings
 * ![](images/icon07about.png) About 
 * ![](images/icon08create.png) Create (requires the [Create](PluginCreate) plugin)
 * ![](images/icon09rss.png) RSS (requires the [RSS](PluginRSS) plugin)

### Left Side Menu

<img src='images/leftside.png' align='left'/>

 * **State:** Sorts torrents by category
 * **All:** All torrents, running, stopped, seeding, finished.
 * **Download:** Torrents which are downloading (stopped, but incomplete torrents will show here).
 * **Finished:** Finished torrents, (seeding or complete).
 * **Active:** Torrents which are currently uploading or downloading data.
 * **Inactive:** Torrents which are not currently uploading or downloading data.
 * **Error:** Torrents which have received an error notification from the tracker.
 * **Labels:** Lets you sort by label.
 * **Tracker:** Lets you sort by Tracker (Requires the [TrackLabels](PluginTracklabels) Plugin)
 * **Search:** Lets you sort by local Search Query.
 * **Feeds:** Lets you view rss items (requires the [RSS](PluginRSS) plugin).
 
<br clear='both'/> 

### Tabs ![](images/tabs2.png)

The Tabs on the lower half of the screen allow access to various types of information.  Some of these items are only available by plugin.
The tabs are:
 * **General** : This tab is exactly what it sounds like, general information for whatever torrent you have selected.  You can also find remaining disk space here.
 * **Files** : This tab shows all files or parts for the current torrent selected, and download status of each.  You can use this tab to set per-file download priority. (Can also be used to download via http if you have [Data](PluginData) plugin installed).
 * **Trackers** : This tab shows the tracker(s) for the current torrent selected.
 * **Peers** : This tab displays peer information for the current torrent. (Will also show country flag for each peer if [GeoIP](PluginGeoIP) is installed).
 * **Speed** : This tab shows a graph of upload and download speed over the last few minutes.
 * **Plugins** : This tab shows installed and active plugins.
 * **Trafic** : This tab shows per tracker, and overal Traffic statistics in a variety of time intervals. (Requires [Traffic](PluginTrafic) Plugin).
 * **Chunks** : This tab shows which pieces of a torrent have downloaded (Requires [Chunks](PluginChunks) Plugin).
 * **Logger** : This tab shows error messages, and other system events.

### Bottom Menu Bar ![](images/bottomrg.png)

The Bottom menu bar was added in ruTorrent 3.0. It shows general "total" speed information, and can be used to set the server Throttle level. Also shows remaining space if you have [Diskspace](PluginDiskspace) installed.

## General Use

Now that you know where the buttons are, this section is designed to explain how to use them.

### Adding Torrents

To begin adding torrents, click the "add a torrent" menu button (![](images/icon01start.png))

This should open the following menu:

![](images/addmi.png)

This gives you 2 options for adding torrents

#### Add torrent via url

If you know the url for the torrent you wish to download, you can just add it like shown in the following screenshot *(note: you can leave the directory space blank if you like, doing so will download to the base download directory set in your .rtorrent.rc)*

![](images/addurlc.png)

#### Add torrent via direct upload of .torrent file

You might find it more convenient to download the .torrent file, and uploaded to the webui.  To do this, click the "Choose file" button, this should open a window like this:

![](images/addtorrent1.png)

Simply browse to the .torrent file you wish to add, and click "open" *(or "ok" on some browsers)*. This should add the .torrent file to the location where "Choose file" was previously.

![](images/addtorrent2.png)

Now, simply click "Add File"

### Stop, Pause, Remove

There are 2 methods to stop, pause or remove torrents.

#### Using the Menu Bar buttons

This is really almost self explanatory...but you can use the top menu buttons to stop pause and remove torrents.  To do so, simply select a torrent you wish to control:

![](images/controls.png)

and click the option on the top bar you wish to use.

 * to stop click ![](images/icon05stop.png)
 * to pause click ![](images/icon04pause.png)
 * to remove click ![](images/icon02remove.png)

#### Using the right click menu

You can also right click a torrent from the list, bringing up a menu with different options.  

*(note: some of the options in the screenshot below are only available by plugin.  See [Plugins](Plugins) for more details)*

![](images/rightclick.png)

### Local Search

A new "local search" has been included with the base since 3.0.  This is infact the default option in 3.0:

![](images/localsearch.png)

The local search option allows you to search the current list of running torrents. It also adds a new menu category for each search on the left hand of the screen which will stay open until you close the webui or manually remove it.

![](images/localsearchubuntu1.png)

![](images/localsearchubuntu2.png)

![](images/localsearchubuntu3.png)