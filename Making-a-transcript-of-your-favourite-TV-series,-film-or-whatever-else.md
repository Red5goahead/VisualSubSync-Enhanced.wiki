[back to Wiki home...](Home)

Requirements:

VisualSubSync Enhanced installed
A multimedia file you want to make a subtitle for. VisualSubSync Enhnced work using Lav codec so it's compatible with most of containers and audio /video format supported by Ffmpeg

###Creating the project

Here we go, let's start VisualSubSync and choose in the menu File>New Project…
I use the little browse button (A) to select my video. Once it's done I get this screen:

![](http://i.imgur.com/W8Hm4oB.png)

For the Audio WAV form choose I keep Peek file checked so the peak will be extracted at the next step.
The 3 last fields (Subtitle, VO/other reference file and project file) are automatically pre-filled, I keep them like that.

![](http://i.imgur.com/LZYuPGK.png)

You can do some kinds of conversions also, before create project. Sometimes the container might be corrupted and not compatibile with the extraction process. Convert the source with an elementary audio could be useful. Select from the list the quick operation and click on the right button to start the quick process (FFmpeg shall be involved)

![](http://i.imgur.com/VtzvDnH.png)

Now I click the Create new project button (B), and I get to the Extract WAV dialog below:

If our video file as several audio stream we can select one in the Stream to extract combo box (visible only when multiple audio tracks are embedded)

For the WAV extraction we have 3 different choices
In the 3 cases a peak file will be created. A peak file contain a highly reduced resolution version of the WAV file, which is used to display the audio form. Using the WAV file directly will be too slow, it will require to process a too large amount of data.
If you choose Only create peak file the video file will be used for audio preview so no more space will be required on your HD, but it's less efficient for audio preview, you will have a little start delay for example.
The Simple extraction option will just decompress the audio stream without any modification, so it can create quite big files.
I advise to use the last option Convert to reduce file size, it will create a WAV in a little reduced resolution but keeping enough quality to have a still comfortable listening.

Ok, now we are set, I now click the Extract button (C) and we just have to wait now, extraction will take few seconds

###The main window

Finally we are ready to start the real work, this is the main window:

![](http://i.imgur.com/UOnuT6x.png)

The interface can be divided in 5 different parts:

1. the WAV display
2. the playback panel
3. controls for listening, and information about WAV display
4. the subtitle edition, with the number of characters by line in the left part and the subtitle text in the right part
5. the subtitle list

An important thing to remember is the shortcut used to control the WAV display part:

* Zoom-in/out centered on mouse cursor position: mouse wheel up/down.
* Left/right panning: middle button mouse press + mouse left/right.
* Faster left/right panning: shift key + middle button mouse press + mouse left/right.
* Selection: mouse left click.
* Expanding selection : shift key + mouse left click.

###Adding subtitles

Ok, let's add a subtitle now.
First, I zoom a bit using mouse wheel up and go to start of the audio stream using the little grey scrollbar, then I start playing using the play button or F1. I select a part of the WAV display using mouse left click and to check that I have the right part I press F1 again to listen to the audio. I readjust the selection keeping the shift key pressed and left clicking in the WAV display part. Once I'm satisfied I right click in the WAV display part and select Add subtitles (1)

![](http://i.imgur.com/sZaCorA.png)

###Error checking

Some time later…. Ouff I've finished typing all the text.
Lets's use the error checking function now, it's available from the menu Edit>Error checking>Check errors.

![](http://i.imgur.com/CkUyRu6.png)

![](http://i.imgur.com/eAluuWhm.png)

Different types of error are reported, 4 at the moment:
Overlapping : An error is detected when the subtitle overlap on next subtitle.
Too short display time : An error is detected when the number of Char/s is strictly superior to a specified value.
Too long display time : An error is detected when the number of Char/s is strictly inferior to a specified value.
Too long line : An error is detected when the line length in a subtitle is strictly superior to a specified value.
You can configure this in the preferences. Edit>Preferences…
Double clicking on a line will place you on the subtitle with the error.

When most of the error are corrected we should have pretty good subtitles.

***

_original tutorial is here http://www.visualsubsync.org/tutorials/making-transcript_