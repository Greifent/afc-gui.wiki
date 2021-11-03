# Welcome to the afc-gui wiki!

In this wiki we will explore the usage of afc-gui.

## What is afc-gui
afc-gui is a graphic user interface for a program called [asus-fan-control](https://github.com/dominiksalvet/asus-fan-control), it has the final scope of allowing said program to be used more easily by people not familiar with the terminal and introducing other functionalities.

## Usage
The window is composed by 4 sub-windows
### Preset window
This window allow the user to select a preset for the fan of the computer, 100%, 75%, 50%, 25%, 0%. To avoid damaging the computer, regardless of the preset, if the temperature goes above a certain temperature the fan will automatically rump up to 100%, that temperature is laptop-dependent, it is usually around 80°C or 176°F, [here you can see the temperatures for supported laptops](https://github.com/dominiksalvet/asus-fan-control/blob/master/src/data/models).
In this window you can also see the temperature of you laptop, this temperature for now is updated only when a new preset is applied or when the app is launched (I'm working on having it update every second or so).

![](https://github.com/Greifent/afc-gui/blob/master/images/Preset.png)

### Main page
In this page you can enter your own set of temperatures or reset the default ones: if you choose to set your own temperatures they have to be in the following format, 8 numbers separated by a space (ex `60 65 67 70 73 77 81 85`), to apply click `Set custom temps`, when that is pressed it will check that the temperatures are valid, then apply the change. ~~if that test fails it will clear the input box (not yet implemented)~~.

![](https://github.com/Greifent/afc-gui/blob/master/images/Mainpage.png)

### Info page
Here you can find all the info related to your laptop, on the left side the are model info, and on the right the active temperatures, this will be refreshed every time you change the temperatures, either via a preset or using a custom one.

![](https://github.com/Greifent/afc-gui/blob/master/images/Infopc.png)

### About page
This final window shows on the left info on the version of asus-fan-control, and clicking the button on the right it will bring up the wiki for asus-fan-control ~~and this page here(not yet implemented)~~.

![](https://github.com/Greifent/afc-gui/blob/master/images/About.png)


## Issues or feature requests
If you have some issues related with the GUI, or want to see some new features feel free to open an issue [here](https://github.com/Greifent/afc-gui/issues/new/choose)