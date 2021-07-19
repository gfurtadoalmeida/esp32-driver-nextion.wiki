## Preparation

Upload [test_display.hmi](../blob/master/components/nextion/test/nextion/hmi/) on your Nextion display before testing. Be aware that the display project was built using Nextion Editor 1.61.2; you might need to [upgrade your display](https://nextion.tech/faq-items/using-legacy-nextion-devices/) before uploading this project.  

The task watchdog for CPU0 is disabled on the test project. It is needed so we can interact with the test tool.  

The baudrate is set to 115200 on the display ```program.s``` and ESP32 [common_infra_test.h](../blob/master/components/nextion/test/common_infra_test.h)

## On VS Code

1. Build the test project: ```ctrl+shif+p -> Task: Run Task -> Build test```
2. Flash the test project: ```ctrl+shif+p -> Task: Run Task -> Flash test```
3. Monitor the test run: ```ctrl+shif+p -> Task: Run Task -> Monitor test```

You can do it in one command using ```ctrl+shif+p -> Task: Run Task -> Build, flash and start a monitor for the tests```

## With ESP-IDF

All commands must be run on the test runner folder.  
Change the COM port to the one you're using.

1. Build the test project: ```idf.py build```
2. Flash the test project: ```idf.py flash -p COM4```
3. Monitor the test run: ```idf.py monitor -p COM4```
