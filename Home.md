# Welcome to the ProfiSounder wiki!

ProfiSounder is a little java-based tool that plays soundfiles depending on the (virtual) socket states contolled by a [GHL Profilux 3 ex](https://aquariumcomputer.com) or later controller with network connection, for instance, during simulated thunderstorms, rainy days or just as an audio feedback. 

It also works for switches that are not physically connected to anything (PAB bar, dosing station etc.), they just have to be assigned to a desired function in the GHL Control Center.

**Remember this is an early version! Bugs (especially in checking the validity of the "config.xml" file described later) included. Weird behaviour might occur :-)**

## Requirements

The tool should(!) run on any computer or embedded system that has a Java runtime environment of at least version 1.7 installed. I has been tested on Microsoft Windows 7, 64 bit and (briefly) on a Raspberry Pi, Model B. Experiences with other environments are very welcome. In detail, the requirements are:

* Properly installed Java Runtime Environment (https://www.java.com/de/download/) or JDK, version 1.7 or later
* [GHL Profilux 3](https://aquariumcomputer.com) or later connected to your local network

## Usage

Download the Profisounder.zip available in the [Release](https://github.com/MajorTom4711/ProfiSounder/releases) section and unzip it to a place on your harddisk where the tool has write access (a config.ini is written as well as log files under the "logs" subfolder). Prior to start, some sound samples are needed as they are not included as mentioned in the "Sounds" section. In addition, the file "config.xml" must be correctly configured as described in detail on the [[Configuration]] page.

Once configured, the application is started by double clicking the file "ProfiSounder.jar" or, in command line based environments, changing to the selected folder and executing "java -jar ProfiSounder.jar". In desktop environment, it registers a Notification (Tray, Status) symbol. This offers a context menu providing access to a simple Dialog where some basic settings like global volume or mute settings can be changed.

> NOTE: If the file config.xml contains errors, e.g., missing sound files, the tool will most likely quit right after start, hopefully accompanied with an appropriate error message ;-)

Further hints and tips regarding different operating systems will be collected on the [[Environments]] page.

## Sounds

No soundfiles are included in the release. In the subfolder "sounds" that is included in the [Release](https://github.com/MajorTom4711/ProfiSounder/releases) Profisounder.zip file, a text file ist provided that points to some free sound databases. Supported formats are:

* uncompressed audio files (wav, au, aiff), which is the recommended format if there are resource limitations (embedded platforms) or the "loopCount" option is used, see [[Configuration]]
* compressed audio via third party libraries included in the release (see ProfiSounder_lib\LICENSES for license information) 
  * mp3
  * Vorbis (Ogg Vorbis)

I recommend software like [Audacity](audacity.sourceforge.net/) for editing sound files, e.g., remove unwanted passages, or convert them to other formats