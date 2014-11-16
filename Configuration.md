# Configuration file (config.xml)

Before starting the application, the file "config.xml" located in the main application folder has to be configured according to your environment and needs. The file supplied in the release zip file is just for demonstration purposes (in fact, it shows my setup ;-)). Examples of configurations are given at the bottom of this page.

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