This is the page where all the blocs, machines and extensions will be listed and described. 

## Blocs:

Name|icon|craft|function
----|----|-----|--------
AutoLauncher interface|![icon](https://github.com/ElDonad/CCGalacticraftAddons/wiki/ressources/icons/blocks/autoLauncherInterfaceBlock.png)|![craft](https://github.com/ElDonad/CCGalacticraftAddons/wiki/ressources/recipes/autoLaunchInterface.png)|A block that add compatibility between a computer and a [launch controller](https://wiki.micdoodle8.com/wiki/Launch_Controller). Place it next to a launch controller and a computer, and do a `peripheral.wrap(side)` to access his functions. See [functions list](#auto-launcher-functions-accessible-from-computer-attached-to-it) for more details.

### Auto launcher functions (accessible from computer attached to it): 
* **setDestination *(integer newFrequency)* :** Sets the destination frequency of the attached launch controller.
* **setLaunchState *(string newState)* :** Set the launch state of the rocket, among the values : "instant" "10sec", "30sec", "1min", "redstonePowered". Effectively changing the value in the dropdown menu of the launch controller's GUI.
* **setScheduleState *(bool state)* :** Enable or disable the launch scheduling (the red/green box to the left of the automatic launch selection^^). A `setScheduleState(true)` have to be done if you want your launch controller to work. And you can deactivate all sort of inputs temporarly by doing the opposite.

* **getScheduleState *()* :** Get the current launch schedule state : enabled or disabled.

A typical setup for this bloc : ![screenshot](ressources/screenshots/autoLauncherInterface_typical-setup.png)





