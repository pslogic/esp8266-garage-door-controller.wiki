![Garage Door Controller Schematic POC](https://cloud.githubusercontent.com/assets/526750/8289394/cd1bd880-18e1-11e5-8f74-d3e3c723825a.png)

In the actual circuit design, a magnetic door switch would be used to detect the opening status of the garage door (open or closed) while a mechanical relay would be used to emulate the switch closure of a button which is connected in parallel to the wall-mounted garage door button.

In this POC circuit design, a tactile button (doorstatus) is used to test out the input detection of the magnetic door switch  while a LED (remotecontrol) is used to indicate successful output activation of the control signal that would trigger the mechanical relay. For the doorstatus input, the internal pull-up resistor on GPIO5 is used.