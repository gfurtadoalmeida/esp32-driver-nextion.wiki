## Steps

1. Clone this repository and copy the folder ["components/esp32_driver_nextion"](../blob/master/components/esp32_driver_nextion/) to the components folder of your ESP-IDF project.
2. Configure it in ```menuconfig -> Component config -> Nextion Display``` _(optional)_.
3. Include ```esp32_driver_nextion/nextion.h``` in your code.

## Baud Rate

Set the baud rate on the device ```program.s``` using either ```baud``` or ```bauds``` command; **this library does not have automatic baud rate detection**.