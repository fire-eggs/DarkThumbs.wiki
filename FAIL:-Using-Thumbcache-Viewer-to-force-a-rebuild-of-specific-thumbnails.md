Update Sept 12,2021: [the author points out](https://github.com/thumbcacheviewer/thumbcacheviewer/issues/7) the app does not actually remove the thumbnail(s) from the cache. The only way to force a rebuild is to:
1) Make a copy of (not rename) any files to be rebuilt
2) Nuke or rebuild the thumbnail cache.


***

[Thumbcache Viewer](https://thumbcacheviewer.github.io/) is an application which allows you to view the contents of the Windows Explorer thumbnail cache. Here I will attempt to describe how to use the tool to remove specific file thumbnails from the cache, which will force Windows Explorer to rebuild those thumbnails. You probably do not want to have any Windows Explorer window open in icon mode for your target folder(s).

*Note*: while writing this I discovered the app does not handle network paths. You will likely need to map a drive letter for a network location!

1. Run the app.
2. Using the File\Open menu, find the thumbnail cache files. The app does not start you in the correct location, you must browse to the folder yourself. The files are located in:

`C:\Users\<username>\AppData\Local\Microsoft\Windows\Explorer` 

aka 

`%localappdata%\Microsoft\Windows\Explorer`. 

`<username>` represents your system user name.

3. Select all the "thumbcache_xx.db" files which are not 1KB in size. These are all the "active" thumbnail caches.
Here is a screenshot of my cache folder, I will ignore the _1280, _1920, and _2560 files as they are empty.

![](https://github.com/L0garithmic/DarkThumbs/blob/V1.1/doc/thumbcache1.png)

4. Having opened said cache files, the app shows a table that will look something like:

![](https://github.com/L0garithmic/DarkThumbs/blob/V1.1/doc/thumbcache2.png)

Note that the "Filename" column does not match anything on your system, it is internal to the cache!

5. To find the actual file, use the "Tools\Map File Paths" menu. This is the initial view:

![](https://github.com/L0garithmic/DarkThumbs/blob/V1.1/doc/thumbcache3.png)

6. Rather than scan your entire disk, I prefer to narrow the search as much as possible. For example, if I have a file I want to rebuild, I will find the folder in the dialog, and set up the file type appropriately. Here is a screenshot where I'm looking for files in "C:\Temp" and because I'm using DarkThumbs I'm looking for epub, cbr and cbz files:

![](https://github.com/L0garithmic/DarkThumbs/blob/V1.1/doc/thumbcache4.png)

7. Click the "Scan" button, dismiss the popup, and click "Cancel".

8. You can now scroll down the list in the main window [probably sort by Filename first] to find Filenames in the target folder. Here I show the files "mapped" into "C:\temp" as per step 6 above:

![](https://github.com/L0garithmic/DarkThumbs/blob/V1.1/doc/thumbcache5.png)

9. Note there are multiple entries for different sized thumbnails. Select the file(s) you want to be rebuilt, and use the "Edit\Remove Selected" menu to remove them from the cache.

10. Go back to Windows Explorer and see the thumbnails rebuilt.

