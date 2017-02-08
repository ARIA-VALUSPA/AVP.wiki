# 2.1 Release Notes:
* Updated ARIA-Greta from version 1.0.1 to 1.0.4 (Greta changes below extracted from Greta changelog)
* Greta: Added Interruption Tester window for debugging purposes (set it visibile in the ARIA-Greta.ini file with the InterruptionTester.visible variable)
* Greta: Supporting 3 types of reactions to interruptions: HALT, OVERLAP and REPLAN
* Greta: Added a new BML Feedback Receiver ActveMQ module that can listen over ActiveMQ to BML Feedback messages genereted by any external realizer (e.g. when Living Actor is used)
* Greta: Added options in ARIA-Greta.ini to configure the BML Feedback Receiver component (see the Connections (ActiveMQ) section in the ini file)
* Greta: Bug fixes with speech synthesis when reacting to interruptions (time markers in ARIA-Greta are correctly set with the new timing of the reaction)
* Greta: Bug fix for Reaction to interruption (OVERLAP type)
* eMax: Updated eMax to use iCCR as a point detector
* SSI: Arousal, valence, and interest are stored as annotations
* SSI: Added DM logging through the pipeline as Nova annotations

# 2.0 Release Notes:
TODO
