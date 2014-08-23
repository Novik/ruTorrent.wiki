# Plugin Unpack

## Description

This plugin is designed to manually or automatically unrar/unzip torrent data.

## Manual Unpack

To manually unpack a torrent, right click on the seeding torrent and select unpack, like shown in this screenshot:

[![](images/PluginUnpack/snip01.png)](images/PluginUnpack/snip01.png)

You can also launch a manual unpack from the "files" tab as shown here:

[![](images/PluginUnpack/snip02.png)](images/PluginUnpack/snip01.png)

This will open the "Unpack" Dialog window, as shown here:

![](images/PluginUnpack/snip03.png)

If you wish to unpack the data to the directory it is in, simply click "OK" , otherwise, enter a directory in the space provided 
*(note:  having [the _getdir plugin](Plugin_getdir) can be very helpful, otherwise you have to manually type the directory here)*

![](images/PluginUnpack/snip05.png)

Once you click "OK", your file should unpack, showing something like this in the Logger

[![](images/PluginUnpack/snip04.png)](images/PluginUnpack/snip04.png)

## Automatic Unpack

To automatically unpack torrents, you need to open settings

![](images/PluginUnpack/settingsb.png)

Then select "unpack" from the list on the left.  Notice "enable autounpacking", Check this box.

![](images/PluginUnpack/auto01.png)

Next, enter the patch you'd like files unpacked to.

![](images/PluginUnpack/auto02.png)

Notice you have 2 other options: "Torrent Label" and "Torrent Name" these create directories for the unpacked items. If you select both, you'll end up with a directory structure like this:

![](images/PluginUnpack/struct.png)

When you're done setting it up, it should look something like this:

![](images/PluginUnpack/auto03.png)

Click ok to save.

