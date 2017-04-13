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
