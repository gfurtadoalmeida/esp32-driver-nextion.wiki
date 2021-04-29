## Development Guidelines

* Core:
  * Follow the [ESP-IDF code conventions](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/contribute/style-guide.html).
  * The code must run on any ESP32+ hardware.
  * Create tests for every new functionality.
* Examples:
  * Must have an HMI file.
  * HMI must use the basic display version unless an advanced feature is needed.

## Malloc Usage

* nextion_driver_install
* nextion_system_get_text
* nextion_component_get_text

## Project Structure

```text
/
|-- components
    |-- nextion             : The driver
        |-- include         : Includes that can be used by dependent projects
        |-- private_include : Includes that only the driver can use
        |-- src             : Where ".c" files resides
        |-- test            : Tests
            | -- nextion
                 |-- hmi    : Nextion display project used for testing
|-- examples                : Usage examples
    |-- hmi                 : Nextion display project used by the examples
|-- main                    : Where debugging happens
|-- test                    : Test runner
```
