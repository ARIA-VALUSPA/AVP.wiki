# 2.3 Release Notes:
N.B. 2.3 will be released in early July. Release notes here are tentative until actual release.
## Greta
New features: 
 - Added support for changing Information States for ARIA agent, currently supporting 2 Information: Interaction State and Language
  -- Interaction States can be: IDLE | ENGAGING | ENGAGED | DISENGAGING
  -- Language can be: english, french and german
 - Added ActiveMQ support for changing Interaction State and Language from external components
  — Change is possible through a message without payload and properties only, use property “language” and property “interaction-state" with a string value to change, respectively, language and interaction state
  -- The ActiveMQ topic is changable the AgentOutput.ini file (default topic vib.input.aria.InformationStates)
  -- A tester interface to change interaction state and language of the ARIA agent has also been added (make it visible/invisible in the ini config file, via the ARIAInformationStateTester.visible boolean parameter)
Bug Fixes: fixed a bug gazeShift behaviors

# 2.2 Release Notes:
## GRETA: 
* Updated ARIA-Greta from version 1.0.4 to 1.1.0 (Greta changes below extracted from Greta changelog)
* New features:
  * Support for emotion tag in backchannel feedback template (i.e. feedback_empty FML template)
* Improvements:
  - Included Cerevoice engine (Cereproc) for Win32, x64, macOS, Linux32 and Linux64 platforms
  - Redesigned FML Templates now supporting the new Dialogue Manager (retrocompatibility with old version has been kept)
  - The new FML Templates are located in \ARIA-Greta\bin\Examples\ARIA-VALUSPA\FML\Templates-2.0
  - Almost the totality of FML Templates now support Cereproc's <voice emotion="calm|cross|happy|sad"> tag
## CereProc:
* Several bug fixes and improvements: 
  - improved handling of breaks in prosody tags
  - several potential crashs in interruption API have been resolved
  - full support of each interrupt type / boundary type
## Launcher
* Fixed issue which made the IP field unavailable
## SSI
* fixed bug in the kaldi component which caused ASR accuracy issues
## eMax
* updated emotions models
## Dialogue manager
* improved QA matcher
* improved dialog templates
## Framework
* fixed issue with running the system when the host name contains '_'
* fixed bug in reporting the detected face id
# 2.1 Release Notes:
## GRETA:
* Updated ARIA-Greta from version 1.0.1 to 1.0.4 (Greta changes below extracted from Greta changelog)
* Added Interruption Tester window for debugging purposes (set it visibile in the ARIA-Greta.ini file with the InterruptionTester.visible variable)
* Added support for 3 types of reactions to interruptions: HALT, OVERLAP and REPLAN
* Added a new BML Feedback Receiver ActveMQ module that can listen over ActiveMQ to BML Feedback messages genereted by any external realizer (e.g. when Living Actor is used)
* Added options in ARIA-Greta.ini to configure the BML Feedback Receiver component (see the Connections (ActiveMQ) section in the ini file)
* Bug fixes with speech synthesis when reacting to interruptions (time markers in ARIA-Greta are correctly set with the new timing of the reaction)
* Bug fix for Reaction to interruption (OVERLAP type)

## eMax:
* Updated eMax to use iCCR as a point detector

## SSI:
* Arousal, valence, and interest are stored as annotations
* Added DM logging through the pipeline as Nova annotations

# 2.0 Release Notes:
TODO
