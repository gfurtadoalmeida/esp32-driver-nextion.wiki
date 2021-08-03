## Steps

1. Clone this repository and copy the folder ["components/nextion"](../blob/master/components/nextion/) to the components folder of your ESP-IDF project.
2. Configure it in ```menuconfig -> Component config -> Nextion Display``` _(optional)_.
3. Include ```nextion.h``` in your code.

## Baud Rate

Set the baud rate on the device ```program.s``` using either ```baud``` or ```bauds``` command; **this library does not have automatic baud rate detection**.