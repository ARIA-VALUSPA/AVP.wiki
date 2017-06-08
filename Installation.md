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
1. Download and install [VMware Workstation Player 12 for Windows 64-bit](https://my.vmware.com/en/web/vmware/free#desktop_end_user_computing/vmware_workstation_player/12_0)
2. Download and unzip the VM to your hard drive (requires ~ 30 GB disk space and may occupy up to 6 GB RAM)
     + url:       https://hcm-lab.de/cloud/index.php/s/r6x9ha8XD3YJNzn
     + password:  Wonderland2016
3. At the first start of Workstation Player 12 select 'Open a Virtual Machine' and choose 'Ubuntu 64-bit.vmx' from the VM folder (select 'I copied it')
4. Open the network settings 'Player->Manage->Virtual Machine Settings' and select'Network Adapter'
    + Choose 'NAT' if the virtual machine should have access to internet.
    + Otherwise choose 'Host-only'


### Running
#### ASR
1. Select the ARIA image
4. Press 'Play virtual machine'
5. Credentials:
     + username: alice
     + password: Wonderland2016
6. Check the IP address that was assigned to this machine by opening a terminal and running 'ifconfig'. It should be in the format 192.168.*.*. Use this information in the configuration dialog of the system launcher.
5. In your home directory you'll find two scripts 'GERMAN.sh' and 'ENGLISH.sh' to run the ASR for different languages (in different terminal windows)
7. Run the english asr by opening a terminal and typing './ENGLISH.sh'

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