# Running the default scenario
[Explain how to run the Alice scenario]

# Using NOVA to visualise and analyse an interaction

The ARIA-Framework can save all input audio and video, as well as all SSI output. You can use the NOVA visualisation and annotation tool to view all these information streams to help analyse the system, debug it, and potentially create new annotations to retrain particular modules.

To use this, you must first set-up the ARIA-Framework to record all system information. You do this by [ALEX: explain].

Next, you must [download and install NOVA](https://github.com/hcmlab/nova), which is developed by ARIA-VALUSPA but as a separate tool. To load an ARIA-Interaction, go the ARIA\System\Agent-Input\ssi\pipes\all-in-one\log folder and select a session (each session is stored under a unique timestamp, e.g. 2016-12-05_12-45-06). Within the folder you will find a file 'project.nova'. Simply drag'n drop this file to NOVA.

# Creating your own scenario
[The tutorial created by Merijn and UT, essentially]

# Using the SSI output for other projects

The following files are created during a session:

* audio.wav: A PCM audio stream with a sample rate of 16kHz
* video.avi: A AVI video file with a frame rate of 25 fps
* voiceactivity.stream: A SSI stream file with the calculated voice activity (1 dimension, 33.3 Hz)
* arousal.stream: A SSI stream file with the estimated arousal level (1 dimension, 25 Hz)
* valence.stream: A SSI stream file with the estimated valence level (1 dimension, 25 Hz)
* interest.stream: A SSI stream file with the estimated interest level (1 dimension, 25 Hz)
* emax.stream: A SSI stream file with the output of emax (13 dimension, 25 Hz)
* transcription.anno: A transcription with the results of the ASR

A SSI stream is stored in two files and the one ending on ~ contains the stream data in ASCII format. Each line stores a sample and sample values are separated by blank. Likewise, in the annotation ~ file each line stores a segment defined by a start and end point (in seconds) and a label name.

# Extracting Video Features using eMax

