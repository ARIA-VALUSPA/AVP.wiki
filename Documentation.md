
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

# Dialogue Management

## Creating dialogue scenarios
To create scenarios with the ARIA system, we point towards the tutorial on https://github.com/ARIA-VALUSPA/ARIA-System/wiki/ARIA-Framework-Tutorial. Also see the Flipper wiki for standards and methods for writing dialogue templates (https://github.com/ARIA-VALUSPA/Flipper/wiki).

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