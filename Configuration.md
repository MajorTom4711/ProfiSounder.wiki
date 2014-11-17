# Configuration file (config.xml)

Before starting the application, the file "config.xml" located in the main application folder has to be edited according to your environment and needs. The file supplied in the release zip file is just for demonstration purposes (in fact, it shows my setup ;-)). By using the included schema file "config_schema.xsd", the config can be checked for validity.

 Examples of configurations are given at the bottom of this page.
The general structure of the file is shown below:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"  ?>
<sounderConfig defaultSampleRate="5000" xmlns:xi="http://www.w3.org/2001/XInclude" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="config_schema.xsd">
	<switchStateProvider>
		<netPollerOld profiluxAddress="http://192.168.0.200" />
	</switchStateProvider>
	<switch switchNumber="1">
		<onStateChanged previousState="HIGH" durationToMS="3000" oneOfAction="true">
			<playSound soundFile="sounds/Thunder_04.wav" />
		</onStateChanged>
	</switch>
</sounderConfig>
```

The first two lines of the file ("<?xml version..." and "<sounderConfig...") must not be changed except for the attribute _defaultSampleRate_. This indicates how often the tool queries Profilux for changes. It is given in Milliseconds (so, 5000 means 5 seconds) and should not be set too low to minimize the load for the Profilux computer. 5 seconds should suffice for everything besides thunder sounds, see below. Allowed values are between 500 (half a second) and 3600000 (1 hour).

## Switch state provider

The next section, enclosed in the _switchStateProvider_ tags, configures the method how the current switch states are aquired. Currently, the only fully supported mehtod is _netPollerOld_. In the following, the methods and neccesary parameters are outlined. Only one provider is allowed in a config file!

### netPollerOld

Requires the parameter _profiluxAddress_ that can be obtained by using a web browser, accessing the Profilux Web Interface and noting the address displayed in the address bar of the browser. The parameter _switchGroup_
points to the range of switches you are interested in. Possible values are "S1_S24" (switches 1 to 24), "S25_S49" and "S50_S74" (Note that the Profilux only supports 64 switches, so the last setting is not fully usable). It defaults to "S1_S24" if omitted. Only one of the groups can be used at the moment! Example:

```xml
...
<switchStateProvider>
    <netPollerOld profiluxAddress="http://192.168.0.200" switchGroup="S1_S24"/>
</switchStateProvider>
...
```

### netPoller, gpioProvider, gpioProviderNoRoot
> currently NOT supported officially

Briefly, _netPoller_ relies on a new method of switch sampling introduced recently by GHL, but it should not be used because of performance reasons (slow and most likely causes high load for the Profilux). _gpioProvider..._ use the _wiringPi_ library to provide GPIO inputs of the Raspberry pi as "switches". This is currently in testing.

## Switch

One of these groups is required for every switch you want to observe. The parameter _switchNumber_ points to the respective Profilux switch and is required. The attributes _samplingRateLow_ and _samplingRateHigh_ will override the default sampling rate of the tool when set to values greater than 0 if the switch is off (...low) or on (...high) respectively. The sampling rate will be reset to default once the switch changes to the other state (unless both attributes are used). Permitted positive values: see defaultSamplingRate. Nothing is changed if they are omitted or set to negative values. If several observed switches change their values on the same time, the order of processing can be influnced by setting the optional numerical attribute _order_, smaller numbers are processed first. Example:

```xml
...
<switch samplingRateHigh="500" switchNumber="1">
    ...
</switch>
<switch switchNumber="2">
    ...
</switch>
...
```

## state changes

>TBD

## actions

>TBD

## Examples

### Minimal Thunderstorm

Below is a minimal example for thunderstorm sounds. It assumes that you set switch 20 in Profilux (PL) to function "thunderstorm" and switch 21 to "thunder". Two switches are highly recommended. Switch 20 provides a high sampling rate (half a second) during thunderstorms to provide timely thunder sounds after lightnings  or series of lightning. In order to not stress the PL with two many requests while thunderstorms are inactive, the default sampling rate is 5 seconds.

After a series of lightnings, the tool will play back a random thunder sound, choosing another one if the selected one is still playing. In this example it is assumed that the audio files "...wav" are located in the "sounds" subfolder.

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"  ?>
<sounderConfig defaultSampleRate="5000" xmlns:xi="http://www.w3.org/2001/XInclude" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="config_schema.xsd">
	<switchStateProvider>
		<netPollerOld profiluxAddress="http://192.168.0.200" />
	</switchStateProvider>
	<switch samplingRateHigh="500" switchNumber="20">
	</switch>
	<switch switchNumber="21">
		<onStateChanged previousState="HIGH" oneOfAction="true">
			<playSound soundFile="sounds/Thunder_04.wav" />
			<playSound soundFile="sounds/Thunder_01.wav" />
			<playSound soundFile="sounds/Thunder_02.wav" />
			<playSound soundFile="sounds/Thunder_03.wav" />
			<playSound soundFile="sounds/Thunder_04_01.wav" />
			<playSound soundFile="sounds/Thunder_05.wav" />
		</onStateChanged>
	</switch>
</sounderConfig>
```
### Thunderstorm with background

The example above can be extended with a looping "background" Rainfall / -storm etc. sound that is slowly fading in (during one minute) when the thunderstorm starts and fades out once it stops. For this purpose, the entry for switch 20 must be adapted, everything else stays the same. Looping endlessly is achieved by setting the _loopCount_ attribute to a value smaller than 0. With this, it loops until it is actively stopped.

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"  ?>
<sounderConfig defaultSampleRate="5000" xmlns:xi="http://www.w3.org/2001/XInclude" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="config_schema.xsd">
	<switchStateProvider>
		<netPollerOld profiluxAddress="http://192.168.0.200" />
	</switchStateProvider>
	<switch samplingRateHigh="500" switchNumber="20">
		<onStateIs currentState="HIGH" skipActionIfActive="false">
			<playSound fadeInDuration="60000" loopCount="-1" volume="0.5" soundFile="sounds/Rain.wav" />
		</onStateIs>
		<onStateIs currentState="LOW" skipActionIfActive="false">
			<stopSwitchSounds fadeOutDuration="60000" switchNumber="20" />
		</onStateIs>
	</switch>
	<switch switchNumber="21">
		<onStateChanged previousState="HIGH" oneOfAction="true">
			<playSound soundFile="sounds/Thunder_04.wav" />
			<playSound soundFile="sounds/Thunder_01.wav" />
			<playSound soundFile="sounds/Thunder_02.wav" />
			<playSound soundFile="sounds/Thunder_03.wav" />
			<playSound soundFile="sounds/Thunder_04_01.wav" />
			<playSound soundFile="sounds/Thunder_05.wav" />
		</onStateChanged>
	</switch>
</sounderConfig>
```

### Extended

The example delivered within the release zip file extends the ones above by using different sets of thunder sound files for different lengths of flash series delivered by the PL (switch 2) as well as fading the volume of a background sound depending on the state of switch 1 to be more intense during a Thunderstorm. This background sound itself is toggled by the state of switch 3 (timer based pump control for a water stream).

Feel free to experiment ;-)