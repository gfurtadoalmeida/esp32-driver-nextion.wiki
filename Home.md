## Development Guidelines

* Follow the [ESP-IDF code conventions](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/contribute/style-guide.html).
* The code must run on any ESP32+ hardware.
* Create tests for every new functionality.

## Dependencies

* [iot-lib-nextion](https://github.com/gfurtadoalmeida/iot-lib-nextion): portable Nextion library.

## Project Structure

```text
/
|-- components
    |-- nextion             : The driver
        | external          : External libraries
        |-- include         : Includes that can be used by dependent projects
        |-- private_include : Includes that only the driver can use
        |-- src             : Where ".c" files resides
        |-- test            : Tests
            | -- nextion
                 |-- hmi    : Nextion display project used for testing
|-- examples                : Usage examples
|-- main                    : Where debugging happens
|-- test                    : Test runner
```
