For a quick tech walkthrough of the Flame integration and overall Shotgun integration, please see the following video:

MANNE VIDEO GOES HERE

<iframe src="//player.vimeo.com/video/109643850" width="500" height="313" frameborder="0" webkitallowfullscreen mozallowfullscreen allowfullscreen></iframe>

## Supported Versions

The Flame Engine relies on new integration hooks that were added in Flame 2015 Extension 2.  This version (or newer) of Flame *must* be used in order for the Toolkit Flame Engine to function.  For more info on Flame 2015 Extension 2 (including how to get it), reach out to [Flame Support](http://knowledge.autodesk.com/search-result/caas/sfdcarticles/sfdcarticles/Contacting-Autodesk-Flame-or-Smoke-Customer-Support.html).

## Installation

The simplest way to get started with the Flame Engine is to set up a new test project with our example pipeline configuration.  Since the Flame Engine is new and in rapid development, the example configuration is being kept in Github, rather than the Toolkit App Store (where the standard default configuration lives, for example).  Installation is easy and can be done entirely in Shotgun Desktop.  Here's a quick walkthrough:

1: Create a new project in Shotgun and navigate to it in Shotgun Desktop.  Click on the blue "Set Up Project" button to begin:

<center>
<img src='images/setup_project.png' class='drop-shadow'>
</center>

2: Since the Flame example configuration is in Github, choose the Git option in the Select Configuration screen:

<center>
<img src='images/select_config.png' class='drop-shadow'>
</center>

3: Complete the rest of the setup:

<center>
<img src='images/config_process.gif' class='drop-shadow'>
</center>

4. Return to the project view in Shotgun Desktop and Flame is ready to launch!

<center>
<img src='images/flame_launcher.png' class='drop-shadow'>
</center>

## Flame Project Setup

The Flame Engine also helps associate the Shotgun project with a Flame project, and creates it if need be.  This is key to the integration, as it ensures data from Flame gets associated with the right things in Shotgun.  As an added feature, the Flame engine provides functionality for managing the naming conventions of Flame projects as well as the other various settings for the project.

When Flame is launched via Shotgun for the first time, a Flame project creation UI will appear that lets the artist edit the usual settings from the standard Flame project creation screen:

<center>
<img src='images/flame_project.png' class='drop-shadow'>
</center>

But with the Shotgun integration, the settings can be pre-populated with pipeline-friendly values, helping artists quickly get the right thing without having to think about it.  The defaults can be customized via the `project_setup_hook`, which supports the following options:

`use_project_settings_ui`
If set to `True`, the project creation UI will appear.  If `False`, the Flame project will automatically be created based on the rest of the defaults in the hook.

`get_server_hostname`
By default this is set to 'localhost', but it can be overridden if desired.

`get_project_name`
By default this is set to the same value as the Shotgun project, but it can be overridden if desired.

`get_volume`
By default this is set to the first available storage, but it can be overridden if desired.

`get_workspace`
By default Flame will create a default workspace according to its standard workspace creation logic, but it can be overridden if desired.

`get_user`
This will try to associate the user logged into the Flame machine with a user in Shotgun.

`get_project_settings`
This is where the main Flame settings are configured and the hook helps build the Flame project XML stream.  The following parameters *must* be supplied:

* FrameWidth (e.g. "1280")
* FrameHeight (e.g. "1080")
* FrameDepth (16-bit fp, 12-bit, 12-bit u, 10-bit, 8-bit) 
* FieldDominance (PROGRESSIVE, FIELD_1, FIELD_2)
* AspectRatio (4:3, 16:9, or floating point value as string)

Proxy settings can also be supplied.  For more info, see the [Autodesk Wiretap SDK docs](http://images.autodesk.com/adsk/files/wiretap2011_sdk_guide.pdf)!

To view the entire codebase for the project_setup hook, please see our [Github repo for the Flame Engine](https://github.com/shotgunsoftware/tk-flame/blob/master/hooks/project_startup.py). 

## Flame Hooks

Link to Flame docs goes here.