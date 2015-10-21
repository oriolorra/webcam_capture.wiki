Welcome to the webcam_capture wiki!

For the moment, this code just recognizes webcams plugged in your PC. For default, it goes to the webcam integrated into your PC, if it is not recognized or you don't have one, goes to the webcam plugged by USB. If the program doesn't find any webcam, the program stops running.

**COMMANDS TO RUN IT**

After, you have cloned this repo into your pc. Go to "webcam_capture" directory, and execute this:

>>mkdir build (if you already do not have this folder)

>>cd build

>>cmake ..

>>make

>>./webcam_capture

**PACKAGE needed**

-cmake:    
>> sudo apt-get install cmake
