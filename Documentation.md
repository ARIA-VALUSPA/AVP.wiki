
# Behaviour Analysis

Behaviour analysis components eMax, OpenSmile, and ASR run inside SSI.

## SSI

The Social Signal Interpretation (SSI) framework offers tools to record, analyse and recognize human behavior in real-time, such as gestures, mimics, head nods, and emotional speech. Following a patch-based design pipelines are set up from autonomic components and allow the parallel and synchronized processing of sensor data from multiple input devices.

![](https://hcm-lab.de/projects/ssi/wp-content/uploads/2015/02/ssi-scheme.png)

As part of the ARIA Valuspa Platform (AVP), SSI is used to capture and synchronize sensor inputs, pre-process the raw signals, extract high-level features, collect ASR results and model predictions, and provide this information in a coherent way to the other modules. The following table gives an overview of the in- and outputs:

| Input                | Processing                             | Output                                                                 |
| -------------------- | -------------------------------------- | ---------------------------------------------------------------------- |
| Audio (mono, 16kHz)  | Voice activity detection               | 1 for voiced frames, 0 otherwise                                       |
|                      | Automatic Speech Recognition (see ASR) | Json string with a n-best list of the recognized words                 |
|                      | Paralinguistic feature extraction (see OpenSmile) and prediction into high-level categories using pre-trained Support Vector Machines (SVM) | Probability scores [0..1] for Age (4 class), Gender (3 class), Arousal and Interest (fused) |
| Video (rgb, 640x480) | Facial feature extraction (see Emax) and inference of high-level concepts with a Bayesian Network | Probability scores [0..1] for Valence and Interest (fused) |
|                      | Basic emotion scores (see Emax)        | Scores for Neutral, Anger, Disgust, Fear, Happiness, Sadness, Surprise |

Intermediate processing steps are monitored in different windows:

![](img/all-in-one-final.png)

Finally, all information is combined into a single XML string and is published on an ActiveMQ topic:

```xml
<user>
    <arousal short="0.915004" long="0.894549" diff="0.020455" />
    <valence short="0.323318" long="0.387543" diff="-0.064226" />
    <interest short="0.648549" long="0.742004" diff="-0.093455" />
    <gender male="0.320044" female="0.679956" />
    <age child="0.056634" youth="0.037581" adult="0.664533" senior="0.241252" />
    <head horizontal="0.841560" vertical="0.395168" activity="0.375328" />
    <voice active="0.120829" />
    <speech time="4.5" dur="3.0" isnew="1">Hello Alice, how are you</speech>
    <face id="1" />
    <emotions neutral="0.13" anger="0.18" disgust="0.27" fear="0.00" happiness="0.32" sadness="0.01" surprise="0.09" />
</user>
```

In SSI, a processing pipeline is defined using a xml-based language. Pipeline files have the file extension ``.pipeline``. In the following, we give some pipeline snippets to illustrate the basic usage:

* SSI components are outsourced into dll's and loaded at run-time:

``` xml
<register>		
  <load name="audio" />
  <load name="camera"/>
</register>
```

* Connect a camera sensor:

``` xml
<sensor create="Camera" option="options/camera" fps="25.0">
   <output channel="video" pin="video" size="2.0s"/>
</sensor>
```

* Forward the image stream to Emax:

``` xml
<transformer create="EMaxTransformer" modelPath="$(emax:model)">
  <input pin="video" frame="1" async="true"/>
  <output pin="emax"/>
</transformer>
```

* Overlay the video with the detected face position and visualize it:

``` xml
<consumer create="VideoPainter:paint-video" title="VIDEO" flip="true" type="1" relative="true" swap="false">
   <input pin="video;emax" frame="1"/>		
</consumer>
```

* Connect an audio sensor:

``` xml
<sensor create="Audio" option="options/audio" sr="16000" scale="true">
  <output channel="audio" pin="audio"/>		
</sensor>
```

* Extract audio features with OpenSmile:

``` xml
<consumer create="TupleEventSender" address="feature@audio">
  <input pin="audio" address="vad@audio" state="nonzerodur">
     <transformer create="OSWrapper" configFile="$(config)"/>
  </input>
</consumer>
```

* Detect the gender of the user:

``` xml
<object create="Classifier:cl-gender" trainer="$(model:root)$(model:gender)" address="gender@audio">
  <listen address="feature@audio"/>
</object>
```

Strings in the format ``$(variables)`` are variables and defined outside the pipeline in separate configuration files with the file extension ``.pipeline-config``, e.g.:

``` xml
# sync

sync:pipe:port  = 1111
sync:notify:url = udp://255.255.255.255:2222

# logging

log:use  	= true
log:dir 	= log
log:role:user   = user
log:role:agent  = agent
```

The pipeline used by the AVP is located in ``ARIA\System\Agent-Input\ssi\pipes\all-in-one-final\``. Processing is distributed over several files:

| File | Task |
| ------------- | ------------- |
| ``all-in-one-final`` | The core pipeline, which connects the sensors (microphone and camera) and includes the other pipelines. |
| ``audio-processing`` | Applies audio processing to the the raw waveform. |
| ``video-processing`` | Applies video processing to the raw image stream of the camera. |
| ``interest-processing`` | Fuses audio and video information into a single interest score with a Bayesian Network. |
| ``asr-kaldi`` | Does the communication with the speech recognition module. |
| ``recording`` | Logs the interaction and processed streams for later analysis. |
| ``visualization`` | Displays graphs to monitor the processing. |

For further reading please refer to the official [documentation](https://rawgit.com/hcmlab/ssi/master/docs/index.html):

## eMax

### Output Video Features

* Action Units [1 2 4 12 25]
* Six basic emotions
* Facial Point Locations
* Head pose in 6 Degrees of Freedom
* Face presence
* Face location

eMax can also be ran in standalone mode, not using SSI. In this mode, it can output all the features listed above.

### Periodical Video Features

When ran in standalone mode, eMax can output statistics of a subset of the output video features (AUs, emotions, facial point locations, and head pose). You can specify the time window over which features are computed, in seconds, and the stride determining the delay between consecutive windows being applied. The statistics computed over the time window (period) are the mean and standard deviation of the features, and the mean and standard deviation of the delta features (features of at time t minus features at time t-1).

## OpenSmile

## ASR

The `run` directory inside the `Module-ASR` folder of this repository contains a universal script called `launch-asr.sh` used to run the ASR server passing all the options to control the behaviour of the execution, for example, select language, mode, end-point detection, ..etc. The script should be run as:

`./launch-asr.sh --lang [en|de|fr] --socket [ex: 8888] --epoint [true|false] --nbest [n >= 1] --mode [inc|utt] --beamv [ex: 10] --lbeamv [ex: 6] --maxactive [e.g. 2000]`

* `lang`: desired language - English (en), German (de), or French (fr). 
* `socket`: socket number where the audio will be received (4 digit number).
* `epoint`: turn on (true) or off (false) the Kaldi's end-point detection.
* `nbest`: the number of items in the N-best list. The N-Best list contains N ranked hypotheses for the user’s speech, where the top entry is the engine’s best hypothesis. When the top entry is incorrect, the correct entry is often contained
lower down in the N-Best list.
* `mode`: ASR decoding mode. If set to "inc" it will start the ASR server in incremental mode. In this mode, the decoded output starts immediately when the speech is received and provides transcriptions as soon as a word is detected. The output changes over time as more speech segments are received. When the utterance ends (i.e. end-point is detected), the decoded output is refined using the full utterance. If mode is set to "utt", the ASR will only output the full utterance (i.e. when end-point is detected). 
* `beamv`: used during graph search to prune ASR hypotheses at the state level. It determines the number of hypotheses tested in the forward pass of the decoding. Default value is 10 (optimized during development).
* `lbeamv`: used when producing word level lattices after the decoding is finished. It is used to prune the lattice even further before it is saved/output. Some decoders refer to this as the backward pass beam. Lattice beam is typically smaller than the normal beam and it's purpose is to limit the final size of the lattice (i.e., depth, or number of alternatives at each time step). Default value is 10 (optimized during development).
* `max-active`: the maximum number of states that can be active at one time in the decoder (defaults to 2000 - we recommend to keep this value).

**If it is necessary to automatically restart the ASR server (e.g., after a crash), then the `launch.sh` script should be used instead. In this case, the parameters described above should be set inside the file rather than passed inline (it is simpler to do it like this anyway, but you can change it). This script will start the ASR server by calling `launch-asr.sh` with the specified parameters, and periodically monitor the status of the process. If it crashed, then it will restart the process with the same parameters.**

The output returned from an ASR server to the client machine (normally a Windows machine running SSI, or the ARIA_ASR-Client script provided) include a general header with relevant information about the transcription as well as further lines that depend on the options passed to the main "launch.sh" script. Below you can find a description of the ASR server raw output. **For testing purposes we also provide a standalone ASR client that parses the server output and prints it to the screen in plain text and JSON format. To use it go to folder `standalone-client` and read the instructions provided**.   

### Output format (raw)

#### Header
This is a sample header:
`RESULT:NUM=5,FORMAT=WSE,RECO-DUR=8.26,INPUT-DUR=5.31,INPUT-TIME-START=0,INPUT-TIME-END=5.31`

* `RESULT:NUM=X` - X is an integer indicates the number of words in the segment being outputted
* `FORMAT=X` - XXX is a string indicating the the format of the result to follow: WSE (word-start-end) / WSEC (word-start-end-confidence)
* `RECO-DUR=X` - X is an float indicating the amount of time (in seconds) that the ASR machine needed to transcribe the segment
* `INPUT-DUR=X` - X is an float indicating the the length (in seconds) of the segment transcribed
* `INPUT-TIME-START=X` - X is an float indicating the the start time of the segment being transcribed (this value is relative to reception of the first segment in the session)
* `INPUT-TIME-END=X` - X is an float indicating the end time of the segment being transcribed (this value is relative to reception of the first segment in the session, i.e., INPUT-TIME-START+INPUT-DUR)

#### Transcription
After the header, the actual transcription follows. Below we describe the output format in each transcription mode (`utt with nbest=1`, `utt with nbest>1`, and `inc`).

##### mode="utt" and nbest=1

After the end-point is detected, the output to the socket will be "one" sentence in the form:

    RESULT:NUM=X,FORMAT=WSE,RECO-DUR=X,INPUT-DUR=X,INPUT-TIME-START=X,INPUT-TIME-END=X

    word_1
    word_2
    .....
    word_m
    RESULT:DONE  # mark of segment end

Concrete example (using the file `test_matthew.wav` under `test_audio`):

    RESULT:NUM=1,FORMAT=WSE,RECO-DUR=3.78344,INPUT-DUR=2.16,INPUT-TIME-START=0,INPUT-TIME-END=2.16

    HALLO
    RESULT:DONE

    RESULT:NUM=4,FORMAT=WSE,RECO-DUR=4.95791,INPUT-DUR=2.85,INPUT-TIME-START=2.16,INPUT-TIME-END=5.01

    MY
    NAME
    IS
    MATTHEW
    RESULT:DONE

    RESULT:NUM=4,FORMAT=WSE,RECO-DUR=4.67341,INPUT-DUR=2.64,INPUT-TIME-START=5.01,INPUT-TIME-END=7.65

    A
    YOU
    ENJOY
    YOURSELF
    RESULT:DONE

    RESULT:NUM=3,FORMAT=WSE,RECO-DUR=3.6339,INPUT-DUR=2.14,INPUT-TIME-START=7.65,INPUT-TIME-END=9.79

    WHAT'S
    THE
    DEAD
    RESULT:DONE

    RESULT:NUM=1,FORMAT=WSE,RECO-DUR=4.19895,INPUT-DUR=2.31,INPUT-TIME-START=9.79,INPUT-TIME-END=12.1

    OH
    RESULT:DONE


##### mode="utt" and nbest>1

After the end-point is detected, the output to the socket will be:

    RESULT:NUM=X,FORMAT=WSE,RECO-DUR=X,INPUT-DUR=X,INPUT-TIME-START=X,INPUT-TIME-END=X

    word_1
    word_2
    .....
    word_m
    (0)          # mark of 1st best end
    word_1
    word_2
    .....
    word_v
    (1)          # mark of 2nd best end
    ...
    word_1
    word_2
    .....
    word_w
    (n-1)        # mark of nth best end
    RESULT:DONE  # mark of segment end

Concrete example (using the file `test_matthew.wav` under `test_audio` with nbest set to 3):

    RESULT:NUM=1,FORMAT=WSE,RECO-DUR=3.62239,INPUT-DUR=2.16,INPUT-TIME-START=0,INPUT-TIME-END=2.16

    HALLO
    (0)
    RESULT:NUM=1,FORMAT=WSE,RECO-DUR=0.000172,INPUT-DUR=0,INPUT-TIME-START=2.16,INPUT-TIME-END=2.16
    HELLO
    (1)
    RESULT:DONE

    RESULT:NUM=4,FORMAT=WSE,RECO-DUR=4.86158,INPUT-DUR=2.85,INPUT-TIME-START=2.16,INPUT-TIME-END=5.01

    MY
    NAME
    IS
    MATTHEW
    (0)
    RESULT:NUM=4,FORMAT=WSE,RECO-DUR=0.000178,INPUT-DUR=0,INPUT-TIME-START=5.01,INPUT-TIME-END=5.01
    MY
    NAME
    IS
    MATHIEU
    (1)
    RESULT:NUM=4,FORMAT=WSE,RECO-DUR=7.6e-05,INPUT-DUR=0,INPUT-TIME-START=5.01,INPUT-TIME-END=5.01
    MY
    NAME
    IS
    MATTHIEU
    (2)
    RESULT:DONE

    RESULT:NUM=4,FORMAT=WSE,RECO-DUR=4.41689,INPUT-DUR=2.64,INPUT-TIME-START=5.01,INPUT-TIME-END=7.65

    A
    YOU
    ENJOY
    YOURSELF
    (0)
    RESULT:NUM=4,FORMAT=WSE,RECO-DUR=0.000124,INPUT-DUR=0,INPUT-TIME-START=7.65,INPUT-TIME-END=7.65
    A
    YOU
    ENJOYING
    YOURSELF
    (1)
    RESULT:NUM=4,FORMAT=WSE,RECO-DUR=6.9e-05,INPUT-DUR=0,INPUT-TIME-START=7.65,INPUT-TIME-END=7.65
    THE
    YOU
    ENJOY
    YOURSELF
    (2)
    RESULT:DONE

    RESULT:NUM=3,FORMAT=WSE,RECO-DUR=3.54695,INPUT-DUR=2.14,INPUT-TIME-START=7.65,INPUT-TIME-END=9.79

    WHAT'S
    THE
    DEAD
    (0)
    RESULT:NUM=3,FORMAT=WSE,RECO-DUR=9.6e-05,INPUT-DUR=0,INPUT-TIME-START=9.79,INPUT-TIME-END=9.79
    WHAT'S
    THE
    DAY
    (1)
    RESULT:NUM=3,FORMAT=WSE,RECO-DUR=5.8e-05,INPUT-DUR=0,INPUT-TIME-START=9.79,INPUT-TIME-END=9.79
    WHAT'S
    THAT
    DAY
    (2)
    RESULT:DONE

    RESULT:NUM=1,FORMAT=WSE,RECO-DUR=4.03749,INPUT-DUR=2.31,INPUT-TIME-START=9.79,INPUT-TIME-END=12.1

    OH
    (0)
    RESULT:NUM=1,FORMAT=WSE,RECO-DUR=0.000108,INPUT-DUR=0,INPUT-TIME-START=12.1,INPUT-TIME-END=12.1
    AH
    (1)
    RESULT:NUM=1,FORMAT=WSE,RECO-DUR=5.7e-05,INPUT-DUR=0,INPUT-TIME-START=12.1,INPUT-TIME-END=12.1
    IT
    (2)
    RESULT:DONE

##### mode="inc"

    By default nbest=1 is assumed. While end-point is not yet detected, the output to the socket
    will be "one" (partial) sentence with a marker of the end of partial output. When the end-point
    is detected (i.e. the segment ends completely till the end), the final refined 1-best sentence
    will be the output. The full output format takes the form: (note the number of words will be growing
    over time while outputing partial sentences)

    word_1
    RESULT:PART  # mark the end of a partial output (ex: 1 word)
    word_1
    word_2
    RESULT:PART  # mark the end of a partial output (ex: 2 words)
    .
    .
    .
    word_1
    word_2
    ...
    word_m
    RESULT:PART  # mark the end of a partial output (ex: m words)
    RESULT:DONE  # mark of segment end

Concrete example (using the file `test_matthew.wav` under `test_audio`):

    RESULT:NUM=1,FORMAT=WSE,RECO-DUR=1.34063,INPUT-DUR=0.74,INPUT-TIME-START=0,INPUT-TIME-END=0.74
    IF
    RESULT:PART
    RESULT:NUM=1,FORMAT=WSE,RECO-DUR=0.637065,INPUT-DUR=1.04,INPUT-TIME-START=0,INPUT-TIME-END=1.04
    IF
    RESULT:PART
    RESULT:NUM=1,FORMAT=WSE,RECO-DUR=0.720335,INPUT-DUR=1.34,INPUT-TIME-START=0,INPUT-TIME-END=1.34
    IF
    RESULT:PART

    RESULT:NUM=1,FORMAT=WSE,RECO-DUR=0.743907,INPUT-DUR=1.64,INPUT-TIME-START=0,INPUT-TIME-END=1.64

    HALLO
    RESULT:PART

    RESULT:NUM=1,FORMAT=WSE,RECO-DUR=0.582068,INPUT-DUR=1.94,INPUT-TIME-START=0,INPUT-TIME-END=1.94

    HALLO
    RESULT:PART

    RESULT:NUM=1,FORMAT=WSE,RECO-DUR=0.460786,INPUT-DUR=2.18,INPUT-TIME-START=0,INPUT-TIME-END=2.18

    HALLO
    RESULT:DONE

    RESULT:NUM=1,FORMAT=WSE,RECO-DUR=1.17833,INPUT-DUR=0.74,INPUT-TIME-START=2.18,INPUT-TIME-END=2.92

    MY
    RESULT:PART

    RESULT:NUM=1,FORMAT=WSE,RECO-DUR=0.74521,INPUT-DUR=1.04,INPUT-TIME-START=2.18,INPUT-TIME-END=3.22

    MY
    RESULT:PART

    RESULT:NUM=3,FORMAT=WSE,RECO-DUR=0.729053,INPUT-DUR=1.34,INPUT-TIME-START=2.18,INPUT-TIME-END=3.52

    MY
    NAME
    IS
    RESULT:PART

    RESULT:NUM=4,FORMAT=WSE,RECO-DUR=0.732342,INPUT-DUR=1.64,INPUT-TIME-START=2.18,INPUT-TIME-END=3.82

    MY
    NAME
    IS
    MATTHEW
    RESULT:PART

    RESULT:NUM=4,FORMAT=WSE,RECO-DUR=0.626944,INPUT-DUR=1.94,INPUT-TIME-START=2.18,INPUT-TIME-END=4.12

    MY
    NAME
    IS
    MATTHEW
    RESULT:PART

    RESULT:NUM=4,FORMAT=WSE,RECO-DUR=0.684079,INPUT-DUR=2.24,INPUT-TIME-START=2.18,INPUT-TIME-END=4.42

    MY
    NAME
    IS
    MATTHEW
    RESULT:PART

    RESULT:NUM=4,FORMAT=WSE,RECO-DUR=0.715558,INPUT-DUR=2.54,INPUT-TIME-START=2.18,INPUT-TIME-END=4.72

    MY
    NAME
    IS
    MATTHEW
    RESULT:PART

    RESULT:NUM=4,FORMAT=WSE,RECO-DUR=0.56241,INPUT-DUR=2.83,INPUT-TIME-START=2.18,INPUT-TIME-END=5.01

    MY
    NAME
    IS
    MATTHEW
    RESULT:DONE

    RESULT:NUM=1,FORMAT=WSE,RECO-DUR=1.24526,INPUT-DUR=0.74,INPUT-TIME-START=5.01,INPUT-TIME-END=5.75

    A
    RESULT:PART

    RESULT:NUM=3,FORMAT=WSE,RECO-DUR=0.723277,INPUT-DUR=1.04,INPUT-TIME-START=5.01,INPUT-TIME-END=6.05

    A
    YOU
    ENJOY
    RESULT:PART

    RESULT:NUM=4,FORMAT=WSE,RECO-DUR=0.895836,INPUT-DUR=1.34,INPUT-TIME-START=5.01,INPUT-TIME-END=6.35

    A
    YOU
    ENJOY
    YOURSELF
    RESULT:PART

    RESULT:NUM=4,FORMAT=WSE,RECO-DUR=0.662809,INPUT-DUR=1.64,INPUT-TIME-START=5.01,INPUT-TIME-END=6.65

    A
    YOU
    ENJOY
    YOURSELF
    RESULT:PART

    RESULT:NUM=4,FORMAT=WSE,RECO-DUR=0.609802,INPUT-DUR=1.94,INPUT-TIME-START=5.01,INPUT-TIME-END=6.95

    A
    YOU
    ENJOY
    YOURSELF
    RESULT:PART

    RESULT:NUM=4,FORMAT=WSE,RECO-DUR=0.617726,INPUT-DUR=2.24,INPUT-TIME-START=5.01,INPUT-TIME-END=7.25

    A
    YOU
    ENJOY
    YOURSELF
    RESULT:PART

    RESULT:NUM=4,FORMAT=WSE,RECO-DUR=0.621927,INPUT-DUR=2.54,INPUT-TIME-START=5.01,INPUT-TIME-END=7.55

    A
    YOU
    ENJOY
    YOURSELF
    RESULT:PART

    RESULT:NUM=4,FORMAT=WSE,RECO-DUR=0.21781,INPUT-DUR=2.64,INPUT-TIME-START=5.01,INPUT-TIME-END=7.65

    A
    YOU
    ENJOY
    YOURSELF
    RESULT:DONE

    RESULT:NUM=2,FORMAT=WSE,RECO-DUR=1.20421,INPUT-DUR=0.74,INPUT-TIME-START=7.65,INPUT-TIME-END=8.39

    WHAT'S
    THE
    RESULT:PART

    RESULT:NUM=3,FORMAT=WSE,RECO-DUR=0.78569,INPUT-DUR=1.04,INPUT-TIME-START=7.65,INPUT-TIME-END=8.69

    WHAT'S
    THE
    DEAD
    RESULT:PART

    RESULT:NUM=3,FORMAT=WSE,RECO-DUR=0.714262,INPUT-DUR=1.34,INPUT-TIME-START=7.65,INPUT-TIME-END=8.99

    WHAT'S
    THE
    DEAD
    RESULT:PART

    RESULT:NUM=3,FORMAT=WSE,RECO-DUR=0.72408,INPUT-DUR=1.64,INPUT-TIME-START=7.65,INPUT-TIME-END=9.29

    WHAT'S
    THE
    DEAD
    RESULT:PART

    RESULT:NUM=3,FORMAT=WSE,RECO-DUR=0.636414,INPUT-DUR=1.94,INPUT-TIME-START=7.65,INPUT-TIME-END=9.59

    WHAT'S
    THE
    DEAD
    RESULT:PART

    RESULT:NUM=3,FORMAT=WSE,RECO-DUR=0.391152,INPUT-DUR=2.14,INPUT-TIME-START=7.65,INPUT-TIME-END=9.79

    WHAT'S
    THE
    DEAD
    RESULT:DONE

    RESULT:NUM=1,FORMAT=WSE,RECO-DUR=3.24231,INPUT-DUR=1.34,INPUT-TIME-START=9.79,INPUT-TIME-END=11.13

    IT
    RESULT:PART

    RESULT:NUM=1,FORMAT=WSE,RECO-DUR=0.491226,INPUT-DUR=1.57,INPUT-TIME-START=9.79,INPUT-TIME-END=11.36

    AH
    RESULT:DONE

### Output format (JSON)
Within the ARIA framework the output from the ASR server is parsed and converted into a JSON stream. The JSON elements are the following:

* `content` - always set to "ASR_output" (simply to identify the stream)
* `mode` - the mode in which the ASR server was started: 'utt' or 'inc'. Note that this value is obtained from the directly from ARIA framework and not received from the ASR server. If there is a mismatch the parsing will not work as expected (make sure that you start the ARIA framework with the correct ASR parameters as set in the server)
* `nbest` - the number of best transcriptions being sent by the ASR server (>=1). Note that this value is obtained from the directly from ARIA framework and not received from the ASR server. If there is a mismatch the parsing will not work as expected (make sure that you start the ARIA framework with the correct ASR parameters as set in the server).
* `RECO-DUR=X` - X is an float indicating the amount of time (in seconds) that the ASR machine needed to transcribe the segment
* `idur` - a float value indicating the length (in seconds) of the segment transcribed (same as `INPUT-DUR`)
* `rdur` - a float value indicating the amount of time (in seconds) that the ASR machine needed to transcribe the segment (same as `RECO-DUR`)
* `partial` - a boolean value (True/False) indicating whether the transcription(s) are final or intermediate (partial). This value is only meaningful in `inc` mode.
* `transcriptions` - an array with the `nbest` transcriptions of a given segment that includes 3 parameters:
  * `id` - the id of the transcription (integer values between `0` and `nbest-1`)  
  * `nwords` - the number of words in the transcription  
  * `text` - a string with the transcription itself
  * N.B. there may be less than `nbest` lines in this array, as the ASR may not have been able to detect as many possibilities.

Below, you can find an example of a JSON stream:

    {  
      "content": "ASR_output"
      "mode": "utt",
      "nbest": 5,
      "idur": "2.02",
      "rdur": "0.526953",
      "partial": false,
      "transcriptions":
                      [    
                       {
                        "id": "0",
                        "nwords": 4,
                        "text": "ARE YOU ENJOYING YOURSELF"
                       },
                       {
                        "id": "1",
                        "nwords": 4,
                        "text": "ARE YOU ENJOY YOURSELF"
                       },
                       {
                        "id": "2",
                        "nwords": 4,
                        "text": "A YOU ENJOY YOURSELF"
                       },
                       {
                        "id": "3",
                        "nwords": 3,
                        "text": "YOU ENJOY YOURSELF"
                       }
                      ]
    }

# Dialogue Management

## Setting dialogue scenarios
The main purpose of the AVP is to develop scenarios for your own. In our agent, we have developed a Book-ARIA and an Industry-ARIA scenario. For the ARIA Dialogue Manager, and to switch between scenarios, there’s two properties files that need to be adjusted, namely the `aria.properties` file and the `ariaQAM.properties` file.

* In the `aria.properties` file, you can add/remove dialogue templates you want to use in each scenario, or add an extra line of a scenario containing all the dialogue templates you require. In the given `aria.properties` file you can already find the dialogue templates required for the Book-ARIA and Industry-ARIA.

* In the `ariaQAM.properties` file you have to adjust the QA-knowledge base that matches with your dialogue templates of a different scenario. In the current `ariaQAM.properties` we have put both knowledge bases of the Book-ARIA and Industry-ARIA. You can also change the `defaultanswers.txt`, which are replies when the agent doesn’t know what to say, though this is not a necessity when changing scenarios.

Once the correct dialogue templates and knowledge base are set, we’re ready to launch the dialogue manager. Be sure to have Maven installed, and run the `install_flipper.bat` and `update.bat` in the root folder of the Dialogue Manager first. Once the initial setup is done, you can start the `run.bat`.

More specifics on how to write other scenarios can be found on the [wiki](https://github.com/hmi-utwente/Flipper-2.0/wiki) of [Flipper 2.0](https://github.com/hmi-utwente/Flipper-2.0).

## FML selection

Here we describe what steps the system takes to respond to the user. The table below shows two turns in a typical user-agent dialogue. The first column shows who has the turn. The second column shows the verbal utterances during the turn. The third column shows the keywords that are extracted from the NLP component of the user's utterance. The user's intent, computed by the Intent Recognizer in DIT++ terms, is shown in column four. The three remaining columns indicate the user's emotional stance, arousal, and valence computed by the Agent Input block through acoustic and visual features (e.g. prosody, facial expressions).

An illustrated example of user-agent turns with values computed in the Agent Core:

| Turn  | Utterance | Keywords | Intent | Emotion | Arousal | Valence |
| ------------- | ------------- | --| --| --| --| -------------------|
| User | What can you tell me about the white rabbit? | info, white, rabbit | setQuestion | happy | 0.6 | 0.6 |
| Agent | The white rabbit was mean at the tea party. | |  | inform | angry | 0.6 | 0.2 \\ \bottomrule \\

The Intent Recognizer provides to the agent's mental state in the DM the output of its computation indicating that the user had the communicative function of asking a question (`setQuestion` in DIT++) with some additional keywords ('white' and 'rabbit') representing the subject. The Intent Planner picks an `informStatement` FML Template which is intended to provide information and waits until it is the agent's turn to give the response. This FML template, shown in the example below contains a `var` element for a sentence clause that can be filled with the agent's utterance. All the attributes in the template that are changeable are indicated with a question mark.
From the agent's mental state, an angry emotional expression has been computed (emotion alignment with sentiment words, such as 'mean'). The agent's emotional expression can be computed from the mental state, `type` becomes `angry` based on alignment with detected sentiment words in the user's utterance, in this case 'mean'.
The type attribute of the `voice` and `emotion` tags is set accordingly, thus the NVBG system in the Agent Output, upon receiving the transformed FML-APML, can produce the utterance with an angry synthesized voice and behaviours. Finally, given that the Intent Planner does not provide specific values for certainty and emphasis, those attributes obtain a default value (i.e. none). The performative element will produce the appropriate non-verbal behaviour when given in input to the NVBG component in the Agent Output.

The FML Template describing an information statement in DIT++.


    <fml>
        <speech id="s1" start="0.0" language="english" voice="cereproc">
            <alternative id="alt1" name="inform" type="selectable">
                <alt-option ref="opinion"><tm id="tm0"/><voice type='?'><var id="var1" type="sentence"/></voice><tm id="tm1"/></alt-option>
                <alt-option ref="neutral"><tm id="tm0"/><voice type='?'><var id="var1" type="sentence"/></voice></alt-option>
            </alternative>		`
        </speech>
        <emphasis id="emp1" start="s1:tm0" level="?" end="s1:tm1" importance="1"/>
        <emotion id="emo1" type="?" regulation="felt" start="s1:tm0" end="s1:tm1" intensity="1" importance="1.0"/>
        <certainty id="cr1" type="?" start="s1:tm0" end="s1:tm1" intensity="0.5" importance="0.5"/>
        <performative id="p1" type="inform" start="s1:tm0" end="s1:tm1" />
    </fml>



# Behaviour generation

## FML Templates

A list of FML templates can be found in folder of the dialogue manager, usually in "<installed folder>/ARIA/System/Agent-Core-New/data" in the folder "fmltemplates".

The following is the description of the input parameters of FML Templates:

![FML Templates Tags](img/FMLTemplatesTags.png)

General remarks:
* In FML Templates taking in input a **sentence**, the punctuation mark MUST be added. Those are the templates that have a place-holder of type `<aria-variable type="sentence" />`
* The FML Translator supports a pair of special time markers that can be inserted in a place-holder of type `<aria-variable type="sentence" />` for emphasizing a portion of the sentence. For example in the sentence **"I am Alice the virtual agent"** the special time markers can be added in this way: **"I am **`<tm id="DMImpBegin" />`**Alice** `<tm id="DMImpEnd" />`** the virtual agent."**

This is the full list of FML Templates with supported tags and types:

![FML Templates Index Sheet](img/FML-Templates-Index-Sheet.png)

## Special FML Templates
The following are two special templates that can be used for generating back-channel behavior (feedback_empty_n_01.xml) and reactions to user's interruptions (interaction_interruption_reaction_n_01.xml):

### feedback_empty_n_01.xml
Can be used with the parameters **type** and **end** to generate backchannel behaviour of your choice.

Note that the end attribute can be a floating number or a reference (String) to another tag, recommend using floating numbers specifying the desired duration then (given that start is always 0, meaning right now). Otherwise the recommended string reference can be: `end="bc1:start+1.5"`. This sets the end of the backchannel after 1.5s of the start time assuming that the id of the backchannel element is bc1.

### interaction_interruption_reaction_n_01.xml
Can be used to trigger reactions to interruptions with the parameters Reaction Type and ReactionDuration
It is basically an empty template that allows to send greta an empty FML with specific reaction types and their durations

NOTE that ReactionType = replan is not suitable for this empty template, because for replan you actually need new speech and intentions to be sent,
therefore if you wish to use the replan type you can set the ReactionType=replan now in any other template that is available so that it is meant to be a reaction and proper speech and behaviour is generated to transition from currently playing to the new speech and behaviour specified in the FML template

## Setting the agent's background
You can set the environment (i.e. background) in use in the ARIA/System/Agent-Output/bin/Agent-Output.ini file. By default, for the Alice in Wonderland scenario this uses the "environment-ARIADemo2.xml" (N.B.: use "./environment-ARIADemo2.xml" in the config file to set the value)

Below are two example environments:

![Alice default background](img/AliceDefaultBackground.png)

![Alice with a staircase background](img/AliceStairsBackground.png)

## Selecting what behaviour generator to use
You can choose between two behaviour generators that come with ARIA-VALUSPA: GRETA or LIVING-ACTOR (LA).

There is a parameter in the config file (beta brunch) ARIA/System/Agent-Output/bin/Agent-Output.ini that specifies the behaviour realiser to use: GRETA or LIVING-ACTOR. The parameter name is System.animEngine.

If System.animEngine = GRETA the OgrePlayer is launched, the environment is currently work in progress with the new background picture that will replace the 3D office.

If System.animEngine = LIVING-ACTOR, then LA should be running with the agent loaded and the Greta to LA connector launched.

## Testing reaction to interruptions
A tester is available by setting to true the parameter in the config file named InterruptionTester.visible

The window allows you to:
* Select and FML file to test (for example you can use bin/Examples/ARIA-VALUSPA/FML/Interruptions/Presentation.xml)
* Choose the time when the interruption will occur after the FML is sent to the behavior generation system (i.e. ARIA-Greta)
* Choose the type of reaction (and duration of this reaction) that the agent should display:
  * HALT: the agent stops speaking yielding the turn
  * OVERLAP: the agent continues speaking keeping the turn
  * REPLAN: the agent re-plans the discourse with a new FML being sent to ARIA-Greta (in this case another file chooser will appear and you can choose, for example, the file located at bin/Examples/ARIA-VALUSPA/FML/Interruptions/Replan.xml)
* Hit Test and you will see the selected FML file being played and after the time specified (in second) the simulated user interruption occurring and so the reaction according to the type and duration parameters being chosen.

Note that these reactions to interruptions are available also in the form of FML-Templates and they can be parametrized by the Dialogue Manager:
* For HALT and OVERLAP: use interaction_interruption_reaction_n_01.xml where you can specify reaction_type="HALT" | "OVERLAP", and reaction_duration (see below)
* For REPLAN: you can choose any FML Template and specify (in the header) reaction_type="REPLAN" and reaction_duration

In addition to reaction_type, in the template mentioned above (or in any template when type is replan) you can specify the reaction_duration:
* EXTRA_SHORT: immediate
* SHORT: end of current word
* MEDIUM: end of next word or sentence
* LONG: end of sentence

Remember to set composition="replace" in the FML Templates (if not yet done) to make reactions work.

# Unity3D

Unity3D support is not yet available in AVP 3.0, but it is expected by the end of April 2018!
