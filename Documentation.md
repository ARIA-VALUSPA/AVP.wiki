
# Behaviour Analysis

Behaviour analysis components eMax, OpenSmile, and ASR run inside SSI.

## SSI
https://myweb.rz.uni-augsburg.de/~wagjohan/openssi/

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


# Behaviour generation

## FML Templates

A list of FML templates can be found in the following Google Doc:
[FML table](https://docs.google.com/spreadsheets/d/1lGYr_nW_zc8PNruwIBbw-dhm1Ts_VFFBNZybGn28i68/edit#gid=0)

Below is a description of some of these templates:

### feedback_empty_n_01.xml
Can be used with the parameters type and end to generate backchannel behaviour of your choice
For possible values that you can assign to type and end please see the updated design table in the following deliverable, section 2.2: 

https://drive.google.com/file/d/0B_Wwmu__kRHUanVjTm9fcS0wTzg/view

Note that the end attribute can be a floating number or a reference (String) to another tag, I recommend using floating numbers specifying the desired duration then (given that start is always 0, meaning right now)
Alex should be fixing a bug (noted on git) in the template translator for accepting both float numbers and strings for the end attribute

### interaction_interruption_reaction_n_01.xml
Can be used to trigger reactions to interruptions with the parameters Reaction Type and ReactionDuration
It is basically an empty template that allows to send greta an empty FML with specific reaction types and their durations

NOTE that ReactionType = replan is not suitable for this empty template, because for replan you actually need new speech and intentions to be sent,
therefore if you wish to use the replan type you can set the ReactionType=replan now in any other template that is available (I modified all of them adding ReactionType and Duration as well)
so that it is meant to be a reaction and proper speech and behaviour is generated to transition from currently playing to the new speech and behaviour specified in the FML template

Possible reaction types and durations can be found in the following table:

[Reaction types and durations](https://docs.google.com/document/d/1asXt98X_7rYFvbNmpZbfNGnGMAMC8JirWXmMgsogkcY/edit)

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
1. Select and FML file to test (for example you can use bin/Examples/ARIA-VALUSPA/FML/Interruptions/Presentation.xml)
1. Choose the time when the interruption will occur after the FML is sent to the behavior generation system (i.e. ARIA-Greta)
1. Choose the type of reaction (and duration of this reaction) that the agent should display:
  * HALT: the agent stops speaking yielding the turn
  * OVERLAP: the agent continues speaking keeping the turn
  * REPLAN: the agent re-plans the discourse with a new FML being sent to ARIA-Greta (in this case another file chooser will appear and you can choose, for example, the file located at bin/Examples/ARIA-VALUSPA/FML/Interruptions/Replan.xml)
1. Hit Test and you will see the selected FML file being played and after the time specified (in second) the simulated user interruption occurring and so the reaction according to the type and duration parameters being chosen.

Note that these reactions to interruptions are available also in the form of FML-Templates and they can be parametrized by the Dialogue Manager:
* For HALT and OVERLAP: use interaction_interruption_reaction_n_01.xml where you can specify reaction_type="HALT" | "OVERLAP", and reaction_duration (see below)
* For REPLAN: you can choose any FML Template and specify (in the header) reaction_type="REPLAN" and reaction_duration

In addition to reaction_type, in the template mentioned above (or in any template when type is replan) you can specify the reaction_duration:
* EXTRA_SHORT: immediate
* SHORT: end of current word
* MEDIUM: end of next word or sentence
* LONG: end of sentence

Remember to set composition="replace" in the FML Templates (if not yet done) to make reactions work.