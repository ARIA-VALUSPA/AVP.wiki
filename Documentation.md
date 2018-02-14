
# Behaviour Analysis

Behaviour analysis components eMax, OpenSmile, and ASR run inside SSI.

## SSI

The Social Signal Interpretation (SSI) framework offers tools to record, analyse and recognize human behavior in real-time, such as gestures, mimics, head nods, and emotional speech. Following a patch-based design pipelines are set up from autonomic components and allow the parallel and synchronized processing of sensor data from multiple input devices.

![](https://hcm-lab.de/projects/ssi/wp-content/uploads/2015/02/ssi-scheme.png)

As part of the ARIA Valuspa Platform (AVP), SSI is used to capture and synchronize sensor inputs, pre-process the raw signals, extract high-level features, collect ASR results and model predictions, and provide this information in a coherent way to the other modules. The following table gives an overview of the in- and outputs:

| Input | Processing | Output |
| ------------- | ------------- | ------------- |
| Audio (mono, 16kHz)  | Voice activity detection | 1 for voiced frames, 0 otherwise |
| | Automatic Speech Recognition (see ASR) | Json string with a n-best list of the recognized words |
| | Paralinguistic feature extraction (see OpenSmile) and prediction into high-level categories using pre-trained Support Vector Machines (SVM) | Probability scores [0..1] for Age (4 class), Gender (3 class), Arousal and Interest (fused) |
| Video (rgb, 640x480) | Facial feature extraction (see Emax) and inference of high-level concepts with a Bayesian Network | Probability scores [0..1] for Valence and Interest (fused) |
| | Basic emotion scores (see Emax) | Scores for Neutral, Anger, Disgust, Fear, Happiness, Sadness, Surprise |

Intermediate processing steps are monitored in different windows:

![](https://github.com/ARIA-VALUSPA/ARIA/blob/beta/System/Agent-Input/ssi/pipes/all-in-one-final/media/female.png)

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

sync:pipe:port  = 1111					# port used to synchronize pipelines
sync:notify:url = udp://255.255.255.255:2222		# url to send notifications

# logging

log:use  	= true
log:dir 	= log
log:role:user   = user
log:role:agent  = agent
```

The pipeline used by the AVP is located in ``ARIA\System\Agent-Input\ssi\pipes\all-in-one-final\``. Processing is distributed over several files ending on ``.pipeline``:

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

![FML Templates Tags](https://github.com/ARIA-VALUSPA/ARIA-System/blob/master/DocumentationMaterial/FMLTemplatesTags.png)

General remarks:
* In FML Templates taking in input a **sentence**, the punctuation mark MUST be added. Those are the templates that have a place-holder of type `<aria-variable type="sentence" />`
* The FML Translator supports a pair of special time markers that can be inserted in a place-holder of type `<aria-variable type="sentence" />` for emphasizing a portion of the sentence. For example in the sentence **"I am Alice the virtual agent"** the special time markers can be added in this way: **"I am **`<tm id="DMImpBegin" />`**Alice** `<tm id="DMImpEnd" />`** the virtual agent."**

This is the full list of FML Templates with supported tags and types:

![FML Templates Index Sheet](https://github.com/ARIA-VALUSPA/ARIA-System/blob/master/DocumentationMaterial/FML-Templates-Index-Sheet.png)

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

![Alice default background](https://github.com/ARIA-VALUSPA/ARIA-System/blob/master/DocumentationMaterial/AliceDefaultBackground.png)

![Alice with a staircase background](https://github.com/ARIA-VALUSPA/ARIA-System/blob/master/DocumentationMaterial/AliceStairsBackground.png)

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