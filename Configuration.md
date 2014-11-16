# Configuration file (config.xml)

Before starting the application, the file "config.xml" located in the main application folder has to be configured according to your environment and needs. The file supplied in the release zip file is just for demonstration purposes (in fact, it shows my setup ;-)). Examples of configurations are given at the bottom of this page.

The general structure of the file is shown below:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"  ?>
<sounderConfig defaultSampleRate="5000" xmlns:xi="http://www.w3.org/2001/XInclude" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="config_schema.xsd">
	<switchStateProvider>
		<netPollerOld profiluxAddress="http://192.168.0.200" />
	</switchStateProvider>
	<switch samplingRateHigh="500" switchNumber="1">
		<onStateChanged previousState="LOW">
			<setVolumeSwitch fadeDuration="40000" switchNumber="3" volume="0.6" />
		</onStateChanged>
		<onStateChanged previousState="HIGH">
			<setVolumeSwitch fadeDuration="40000" switchNumber="3" volume="0.1" />
		</onStateChanged>
	</switch>
	<switch switchNumber="2">
		<onStateChanged previousState="HIGH" durationToMS="3000" oneOfAction="true">
			<playSound soundFile="sounds/Thunder_04.wav" />
		</onStateChanged>
	</switch>
	<switch switchNumber="3">
		<onStateIs currentState="HIGH" skipActionIfActive="false">
			<playSound fadeInDuration="60000" loopCount="-1" volume="0.1" soundFile="sounds/Rain.mp3" />
		</onStateIs>
		<onStateIs currentState="LOW" skipActionIfActive="false">
			<stopSwitchSounds fadeOutDuration="60000" switchNumber="3" />
		</onStateIs>
	</switch>
</sounderConfig>
```