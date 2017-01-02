# Introduction

You would like to get familiar with the NOVA annotation tool? Then this is your page! NOVA ( (NOn)Verbal Annotator) is a side project of the Social Signal Interpretation (SSI) framework and provides a graphical tool to describe recorded signals. These description (in the following we call them annotations) can e.g. be used to train classification models and that's really cool!

## Types of Annotations

NOVA supports three types of annotations:

* Discrete:

Discrete annotations consist of a list of labelled time segments. Each segment has a start and and end time (in seconds) and a name (label). Segments can be of varying length, may overlap and possibly there are gaps between adjacent segments. Label names are predefined and written in capital letters. For instance, to describe filler sounds in an speech signal we may choose the classes "HESITATION", "LAUGHTER", and "FEEDBACK". An annotator cannot change the names of labels and has to assign exactly one label to each segment. If none of the labels is applicable the label "GARBAGE" is always available.

* Free: 

Like discrete annotations, but this time annotators are free to choose the label names. This is obviously useful if an annotation task can not easily be reduced to a few labels (for example in case of speech transcriptions). Of course there is the risk that the same phenomenon may be labelled differently (either because a synonym is used or due to misspelling).

* Continuous:

In contrast to discrete annotations, continuous annotations assign numerical values (label score) instead of label names. Also, they have a fixed sample rate, i.e. label scores are assigned in regular intervals. For instance, a sample of 2 Hz means that an annotator has to assign two scores each second. All score values have to be within a fixed interval (defined by a minimum and a maximum score). The value NAN is assigned when no score is applicable.

## Getting Started

You are almost there, but before you can dive into NOVA (in combination with the NOXI Database), please send us an email (<nova@hcm-lab.de>) with your desired username and a preferred password (otherwise we will assign one and no - please do not send us the password you usually use for your online banking). You can access the latest version of NOVA:

https://github.com/hcmlab/nova

We use the develop branch for testing and the master branch for "stable" versions. From time to time you also find binary releases on the "Releases" tab. That might be a good choice if you only want to download the binary. If you live on the edge you also find a prebuild binary in the bin folder that contains the latest updates, even before a new release is pushed.

Note that NOVA works on Windows only (C#, well..). To start the tool run 'nova.exe'. On the first start you should pick a folder on your disk where your media files will be locally downloaded (default is C:\Data). To do so select to 'Database->Change Download Directory' from the menu. For each database a sub directory will be created in this folder. All files that are downloaded during your annotation sessions will go there and help to speed up the process the next time. If you already have the noxi database locally stored, make sure the folder is named aria-noxi and direct the path to it's parent. e.g if you have your files in D:\data\aria-noxi, direct it to D:\data. This way the files will not be downloaded again when you load a session.

If you do not see videos on playback, please make also sure you have the right codecs installed. A good choice is the [K-lite Codec Pack](https://www.codecguide.com/download_kl.htm) (You can leave all settings on default, but make sure to not not install any 3rd party software that comes with the installer)

# Working with Databases

You can either work with files on your disk or you can load annotations and media files from a database. In the following we will explain how to access data from a database.

## General Structure

A corpus is represented by a single database. It holds a list of recorded sessions (linked to a set of media files), a list of annotators (the people who are allowed to create annotations), a list of schemes (see last section), and a list of possible roles (a role describes the function a person adopted within the recording session, e.g. "expert" vs. "novice"). For each session an annotator can have exactly one annotation per scheme and role. Only administrators can create new schemes/roles, delete annotations of other users and assign annotation tasks to a specific user.

## Load Sessions

To start an annotation go to 'Database->Load Session'. The following dialog shows up:

![](http://hcm-lab.de/projects/ssi/wp-content/uploads/2016/11/nova_load_session-2.png)

In the top row enter the server (for noxi it is "137.250.171.233:3389") and the credentials you have received per email (see last section). Pressing 'Connect' will establish a connection to the server (check 'Remember' to automatically connect the next time). If the connection was successful you will see a list of all databases hosted by the server (here 'aria-noxi'). If you select a database the according sessions are loaded. Now select a session and its annotations will be displayed. For each annotation scheme, role and annotator are shown. You will see a column 'Finished', which marks whether an annotation is already completed or needs further editing. The two checkboxes below the list allow to filter only your annotations ('Mine only') and only annotations that are in an unfinished state ('Unfinished only'). This helps to quickly find out which annotations need your attention. If you really want to you can delete your annotations by clicking the '-' button on the top right (no undo!). To select several annotations hold down the 'Ctrl' or 'Shift' button. In the same way you can select media files you want to display during the annotation process from list on the very right. If downloading the media files requires authentication enter username and password below the list (for noxi you will need a login for Nottingham's ftp server, contact Alex (<alex.ghitulescu@gmail.com>) if you don't have one **Update:** Register at [https://noxi.aria-agent.eu](https://noxi.aria-agent.eu) for an account to access  the files, we will change the references to the new webinterface by the end of the year). Now hit 'Ok' to load the selected annotation and media files. If you don't have local copies of the media files yet, they will be downloaded from the server. Depending on the size of the files this may take up a couple of minutes. Please do not interrupt the download this may lead to corrupt files, go and have a beer instead (Prost).

Note: you can select annotations of other users, but when you save them again they will be stored under your username and possibly override your existing annotation! You can prevent the case that you accidentally edit a wrong annotation by turning on the 'Mine only' filter.

# Edit Annotations

Now all annotation and media files are loaded and displayed:

![](http://hcm-lab.de/projects/ssi/wp-content/uploads/2016/11/nova_edit_session.png)

Generally, all media (e.g. videos, but also other signal streams) are displayed in the upper half of the window. All annotation related data is displayed in the lower half of the window. Below the annotation tracks a slider bar is displayed, which allows you to move the displayed clip along the time scale. You can enlarge and shrink the clip by changing the size of the scroll button. If you double-click on the scroll button the whole session is shown (not recommended if you have a lot of labels in your annotation tracks, e.g. when a transcription on word level is loaded). Playback buttons are found on the bottom of the window. Also, you will see a red and a green marker. The red one marks the current playback position (it will move during playback or if you click on a signal track). The green one only moves if you click on an annotation track and helps you to align your labels with the signal tracks. 

## Free Annotation Tiers

To place a new segment right click on the start position of the label, keep button pressed and move the cursor to the end position (or vice-versa). Now release the button and a new segment will be added (and selected). If 'Force Label' is active you will be asked to enter label name and confidence. Otherwise it gets the label that was previously used. To edit an existing segment left click inside the segment (the color of the selected segment will change to blue). If you now move the cursor near the borders two arrows will be displayed and you can change the position by holding down the left mouse button. If you move the cursor towards the center of the segment you can move the whole segment along the track. To change the label hit the 'W' key. Note that you can change the position of a label during playback. If 'Follow Annotation' is active a newly added segment will be immediately played back. Alternatively, you can also jump to a segment by selecting it from the list left to the annotation tiers. It is also possible to select several segments in the list and rename them all at once.

## Discrete Annotation Tiers

Works in the same way as free annotations, but when entering or changing a label a selection dialogue pops up that allows you to select a name from the loaded scheme. Alternatively, you can change the label name of a selected segment by pressing a key between '0' and '9'. For example, if the selected scheme contains three names 'A','B' and 'C' pressing '1' assigns 'A', '2' assigns 'B', and '3' assigns 'C'. Any other numbers and '0' assign the garbage class.

## Continuous Annotation Tiers

To change the values in a continuous track hold down the right mouse button and move the cursor to the desired position within the track. You will notice that the values immediately start to follow the cursor. Hitting 'Ctrl' turns on the live annotation mode. Now a white button is displayed at the left border of the current track and only the value at the current playback position (red marker) will follow your vertical mouse movement (horizontal position of the mouse is ignored). It is no longer required to hold down the right mouse button. This is especially handy to annotate during playback. Hitting 'Ctrl' turns off the live annotation mode and brings back the default behavior.

![](http://hcm-lab.de/projects/ssi/wp-content/uploads/2016/11/nova-edit-continuous.png)

## Save / Finish Annotation

To save changes in the selected tier press 'Ctrl + S'. If you are connected to a database you can store all open annotations select 'Database->Store Session' from the menu. Once you are finished you should selected 'Database->Store Session and mark as finished'. This will set the 'IsFinished' flag to true.

# Not Happy?

Drop us a line: <nova@hcm-lab.de>
or create an issue: https://github.com/hcmlab/nova/issues

# Shortcuts

## General

* 'Alt' + 'Return'

Enter fullscreen mode

* 'Esc'

Leave Fullscreen mode

* 'Space'

Starts or stops playback

* 'Ctrl' + 'S'

Save the selected annotation tier

* 'Shift + Ctrl' + 'S'

Save the selected annotation tier and mark annotation as finished

* 'T' + 'Up / Down Arrow'

Selects Next/Last tier


## Discrete/Free Annotation Tiers

* '0'-'9' | 'Alt' + Left Click | 'W' | 'A' 

Change the label name of the selected segment

* 'Del'

Delete the selected segment or if no segment is selected removes the current tier from the view

* 'W'

Creates a new segment between the red marker and the green marker

* 'Q'

Moves the red marker to start and the green marker to the end of the selected segment

* 'E'

Moves the green marker to the start and the red marker to the end of the selected Segment

* 'Alt' + 'Left / Right Arrow'

Moves the red marker one frame to the left / right

* 'Shift' + 'Alt' + 'Left / Right Arrow'

Moves the green marker one frame to the left / right

* 'Alt' + 'Up / Down Arrow'

Copies the segment to the upper/lower tier

* 'Ctrl + 'C'

Copies the segment

* 'Ctrl + 'X'

Cuts the segment (copy & delete)

* 'Ctrl + 'V'

Pastes the segment to the green cursor position


* 'Ctrl + 'A'

Arrange selected tier to samplerate defined in options



* 'Ctrl + 'R' || F5

Reload selected Tier (either from File, or Database)






