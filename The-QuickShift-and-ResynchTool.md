[back to Wiki home...](Home)

courtesy by Nixxo
# ***The QuickShift and ResynchTool***
# **Preliminary info**

During some broadcasting it happens that the broadcaster puts more commercials in the tv show by compressing the time of the show. This compression is done in a non-linear way to prevent the viewers from spotting it and disturbing the viewing experience. The time compression is more aggressive when there is little action on the screen and less aggresive during close-ups and fast pacing sequences.
We at italiansubs started to spot this tecnique in the early 2010 or even before. I personally got in touch with it when re-syncing the first season of Mad Men (and later on the first season of Breaking Bad as well) from the broadcasted video to the dvd release video.
Fixing the sync line by line with VisualSubsSync was such a time wasting experience that I started to wonder about creating a plugin to speed up the process. I came out with this couple of primitive jsplugin: [ FastShift](https://github.com/nixxo/FastShift) for shifting purposes and [ResynchTools](https://github.com/nixxo/ResynchTools) for non-linear syncing. (both project no longer mantained)

This two plugins were the basis for what after became integrated directly in the VisualSubSync as the two tool called QuickShift and ResynchTool.

The use of the QuickShift panel is pretty self-explanatory so I’ll let to you to test it.


-----

# **The ResynchTool**

The ResynchTool allows you to set various points of synchronization, a.k.a. checkpoints, attatched to some of the lines in your subtitles and the tool automatically syncs the lines between two checkpoints.


***Preferences***
![](http://i.imgur.com/tiLlQce.png)
**1.** The tool can be used in two ways: free and restricted.
    The *free method* (Auto-Reset option OFF) allows you to set checkpoints as you please with no restriction.
    The *restricted mode* (Auto-Reset option ON) works in this way: You HAVE to set the first two checkponts as your start and end limit, then proceed by setting additional checkpoints between these two. When you set a checkpoint outside the range the tool reset itself and it start the new sync task.
**2.** Visual display of the synch range between two checkpoints with colored tile (reccomended)
**3.** Visual display of checkpoints (reccomended)
**4.** Self explanatory; assume if the first checkpoint is to be considered already in sync or not (Do as you please, it’s a personal preferences)
**5.** Debugging purpouses


***Tool dashboard***
![](http://i.imgur.com/t7eQnH2.png)

It's pretty self-explanatory...

-----

#**How-To use the Tool**#

According to how you set up the Option 1 (explained before) I'll start by explaining the *rescricted mode*.

Select the first line you want to work with and click "**+ Insert a new...**" and this will be the result
![](http://i.imgur.com/eCld94D.png)

Now select the last line you want to work with and define the range of lines you are interested in fixing.
To help youself detecting commercial breaks you can use the "Silent Zones" panel...
![](http://i.imgur.com/hNoIK66.png)

Select the line you are interested and then set the cursor where you want that line to start.
![](http://i.imgur.com/IWR2l4b.png)

and after...

![](http://i.imgur.com/Lyx9q2k.png)

Now that you set-up your "working area", range or wathever you want to call it, proceed by adding additional checkpoints between this two.

Some may need to be moved forward...
![prova](http://i.imgur.com/NeU0FiA.png)

others might need to be moved backwards...
![](http://i.imgur.com/5LHoZhw.png)

Add as mach as needed to fix your problematic subtitles.

When finished hit "**Reset all...**", or set-up a new checkpoint outside the range you just finished working on.



[[project_admins]]
[[download_button]]

