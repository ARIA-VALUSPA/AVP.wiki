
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