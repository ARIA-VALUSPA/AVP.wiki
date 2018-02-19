### System requirements
* Modern high-end CPU 
* 8 GB RAM (16 GB or more if running the ASR in a virtual machine)
* CUDA enabled NVidia GPU
* Close talk microphone
* Windows 8 64 bit, Windows 10 64 bit
* Python 3.5.x

### Installation
#### General system
1. Clone or download [this repository] (https://github.com/ARIA-VALUSPA/ARIA-System)
2. Install [Java JDK 8 64 bit](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
3. Add a [new system environment variable](http://superuser.com/questions/949560/how-do-i-set-system-environment-variables-in-windows-10) called JAVA_HOME which points to the JDK installation path, for example "C:\Program Files\Java\jdk1.8.0_112".
    + this is required by ActiveMQ, if ActiveMQ doesn't function properly please refer to [this guide](http://activemq.apache.org/version-5-getting-started.html)
4. Run get_models.bat from the RunMeFirst folder to download all required models.

#### ASR
You can install the ASR on a physical Linux machine, on a Virtual Machine (VM) or on a Linux Subsystem under windows. Nonetheless, we recommend that you use a high-spec physical machine with a GPU running Linux in order to speed up the ARIA-ASR processing.
To install the ARIA-ASR server simply copy the ASR folder from this repository to your target machine (virtual or physical), and run the command `./install-aria-asr.sh` inside the main folder. This will download the latest models for all languages and install the necessary libraries (you will be asked to enter your sudo password).

##### Virtual Machine setup
- If you do not have it installed please download and install VirtualBox. It can be downloaded for free from the official [webpage](https://www.virtualbox.org/).
- Then, Install the Ubuntu Linux distribution in your VM, and then follow the instructions for installing the ARIA-ASR that indicated above.
- Finally, open the network settings if the Virtual Machine. Under 'Adapter 1', click the 'Port forwarding' button. You will see that we created a rule ('Rule 1') that will forward your machine's connections to the Virtual Machine on port 8888. This rule allows you to connect to the ARIA-ASR-VM on the same machine by using 'localhost' as the ASR IP address.

##### Windows Subsystem for Linux (bash) setup
- If not already installed, follow [these instructions](https://msdn.microsoft.com/en-us/commandline/wsl/install_guide) to install  the Windows Subsystem for Linux on Windows 10.
- Then, follow the instructions for installing the ARIA-ASR as shown above.
- If you see error messages like this - `-bash: '\r': command not found` - you may need to run the command `dos2unix install-aria-asr.sh` to modify newline characters so they are Unix / Cygwin compatible.

##### Updating the models
In case there are new models available, simply run the command `./install-aria-asr.sh` inside the main folder.

### Running
#### ASR
The `run` directory inside the `ASR` folder of this repository contains a universal script called `launch-asr.sh` used to run the ASR server passing all the options to control the behaviour of the execution, for example, select language, mode, end-point detection, ..etc. The script should be run as:

`./launch-asr.sh --lang [en|de|fr] --socket [ex: 8888] --epoint [true|false] --nbest [n >= 1] --mode [inc|utt] --beamv [ex: 10] --lbeamv [ex: 6] --maxactive [e.g. 2000]`

* `lang`: set the desired language to English (en), German (de), or French (fr). Note that to the moment, French is still not available.
* `socket`: used to set the socket number to wait for audio on. It could be any 4 digit number.
* `epoint`: used to on/off the end-point detection from kaldi tools.
* `nbest`: used to select the desired number of nbest list to output. Note that in case it is set to 1, a different likkte more efficient binary will be used.
* `mode`: used to select the ASR mode. It may be "inc" for incremental ASR. Here, The decoded output starts directly when speech starts and changes over time as more speech is received. When the utterance ends (i.e. end-point is detected), the decoded output is refined once more to the final decoded utterance and output to a separate line, then the server waits for the next utterance. Initial tests show that performing the end-point detection as a part of this binary by using "--epoint true" is better in this case. The other mode is "utt". Here, either 1- or n-best sentences are output after finishing the utterance (i.e. when end-point is detected). The choice of 1- or n-best depends on the previous option "--nbest".
* `beamv`: used during graph search to prune ASR hypotheses at the state level. It determines the number of hypotheses tested in the forward pass of the decoding. Default value is 10 (optimised during development).
* `lbeamv`: used when producing word level lattices after the decoding is finished. It is used to prune the lattice even further before it is saved/output. Some decoders refer to this as the backward pass beam. Lattice beam is typically smaller than the normal beam and it's purpose is to limit the final size of the lattice (i.e., depth, or number of alternatives at each time step). Default value is 10 (optimised during development).
* `maxactive`: ADD

**If it is necessary to automatically restart the ASR server (e.g., after a crash), then the `launch.sh` script should be used instead. In this case, the parameters described above should be set inside the file rather than passed inline (it is simpler to do it like this anyway). This script will start the ASR server by calling `launch-asr.sh` with the specified parameters, and periodically monitor the status of the process. If it crashed, then it will start it again.**

The output returned from an ASR server to the client machine (normally a Windows machine running SSI, or the ARIA_ASR-Client script provided) include a general header with relevant information about the transcription as well as further lines that depend on the options passed to the main "launch.sh" script. Below you can find a description of the ASR server raw output. **For testing purposes we also provide a standalone ASR client that parses the server output and prints it to the screen in plain text and JSON format. To use it go to folder `standalone-client` and read the instructions provided**.   

#### General System
1. Run 'Start ActiveMQ.bat'
2. Run 'RUN-Alice.bat'
3. Ensure the ASR machine is running and waiting for clients
4. In the configuration dialog that shows, enter the IP address of the ASR machine.
5. For best performance adjust the sensitivity of your microphone so that the audio waveform displayed in a window title 'AUDIO(RAW)' is using the full value range but without clipping:

* sensitivity too low: 

![](https://raw.githubusercontent.com/ARIA-VALUSPA/ARIA-System/master/DocumentationMaterial/mic_too_low.PNG)


* sensitivity too high (causes clipping):

![](https://raw.githubusercontent.com/ARIA-VALUSPA/ARIA-System/master/DocumentationMaterial/mic_too_loud.PNG)


* sensitivity about right: 

![](https://raw.githubusercontent.com/ARIA-VALUSPA/ARIA-System/master/DocumentationMaterial/mic_good.PNG)