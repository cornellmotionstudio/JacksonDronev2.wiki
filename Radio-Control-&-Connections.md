# Connect the RC controller with the Receiver

Refer to the "Traditional Binding" Section in this ExpressLRS guide: [https://www.expresslrs.org/quick-start/binding](https://www.expresslrs.org/quick-start/binding)
 
## Bind Transmitter (radio controller) to Receiver (Drone)

TX = transmitter

RC = radio controller

> [!NOTE]  
> Dylan has a pre-programmed flight controller called **BetaFlight**. Jackson has a **custom flight controller** (it does NOT have BetaFlight or INav). Thus Jackson does not support BetaFlightConfiguration. 

__Step 0__
Uninstall all binding related software (Edge TX Buddy, ExpressLRS Config, Betaflight Config etc) if you tried to do this before and it didn't work.

__Step 1__ :  Install Required Software
* [EdgeTX Buddy](https://buddy.edgetx.org/)
To update the radio to the latest version of EdgeTX, the operating system on our radios
* [ExpressLRS Configurator](https://github.com/ExpressLRS/ExpressLRS-Configurator/releases)
To update the ELRS transmitter and receiver to the latest version of the ELRS protocol

__Step 2__: TX Software

Step 2.1: Open [EdgeTX Buddy](https://buddy.edgetx.org/). Keeping the RadioMaster Boxer/Porcket turned off, plug in the USB-C cable into the top port.

Step 2.2: Select the latest firmware version and then under the radio model, select **RadioMaster Boxer/RadioMaster Pocket**. Press the Flash via USB button to start the updating process. 

*If your Windows computer does not detect your RadioMaster, refer to this [instruction](https://manual.edgetx.org/installing-and-updating-edgetx/having-trouble-updating) and download [ImpulseRC Driver Fixer Tool](https://impulserc.com/pages/downloads).

> [!NOTE]   
> Check which firmware version is in your TX and write down for [compatibility check](https://www.expresslrs.org/quick-start/binding/#compatibility-check). How to check [TX firmware](https://www.expresslrs.org/quick-start/transmitters/firmware-version/) and [Receiver firmware](https://www.expresslrs.org/quick-start/receivers/firmware-version/) version.

Step 2.3: After the process is complete, unplug the radio from the computer.

[For more details, check out this guide](https://oscarliang.com/flash-edgetx/#How-to-Update-EdgeTX)

__Step 3__: RC Software

Follow instructions [from here](https://www.expresslrs.org/quick-start/receivers/firmware-version/#receiver-firmware-version) to check Receiver version and update if necessary.

__Step 4__: Binding Transmitter and Receiver

Use the [Traditional Binding method](https://www.expresslrs.org/quick-start/binding/#traditional-binding) to connect your drone (receiver) with your controller (transmitter). 

Don't forget to do a [Connection Check](https://www.expresslrs.org/quick-start/binding/#connection-check).

## Program RadioMaster to control drone

Jackson controls are built upon the Raspberry Pi Pico, which is the same microcontroller used in ECE 4760 (Digital Systems Design Using Microntrollers).  Prof. Hunter Adams [website](https://vanhunteradams.com/) and [the course](https://ece4760.github.io/) website are good source of information on this topic. Relevant links are copied here.

### Step 1: Install the Raspberry Pi Pico environment

Both guides are based on the [Getting started with Raspberry Pi Pico for C/C++ development guide](https://datasheets.raspberrypi.com/pico/getting-started-with-pico.pdf).

* [Guide for Windows](https://vanhunteradams.com/Pico/Setup/PicoSetup.html)

Follow the instructions to install: ARM GCC compiler, CMake, Visual Studio Code, Build Tools for Visual Studio 2022 (or latest stable version), Python 3 (latest stable version).

 * From the Windows PowerShell:
   * Install the SDK
   ```
   C:\Users\<username>\Pico> git clone -b master https://github.com/raspberrypi/pico-sdk.git
   C:\Users\<username>\Pico> cd pico-sdk
   C:\Users\<username>\Pico\pico-sdk> git submodule update --init
   C:\Users\<username>\Pico\pico-sdk> cd ..
   ```
 
   * Install Examples
   ```
   C:\Users\<username>\Pico> git clone -b master https://github.com/raspberrypi/pico-examples.git
   ```
 * From the **Developer Command Prompt**
   * Set PICO_SDK_PATH  (cmake will later throw an error if you do it through Power Shell):
   ```
   C:\Users\<username>\Pico > setx PICO_SDK_PATH "..\..\pico-sdk"
   ```
   * Close and reopen the **Developer Command Prompt**.

   * Build your code
   ```
    C:\Users\<username>\Pico> cd pico-examples
    C:\Users\<username>\Pico\pico-examples> mkdir build
    C:\Users\<username>\Pico\pico-examples> cd build
    C:\Users\<username>\Pico\pico-examples\build> cmake -G "NMake Makefiles" -DPICO_BOARD=pico_w ..
    C:\Users\<username>\Pico\pico-examples\build> nmake
   ```

* [Guide for Mac](https://vanhunteradams.com/Pico/Setup/PicoSetupMac.html)
> [!WARNING]   
> When you get to **step 2** of installing the toolchain, replace `arm-none-eabi-gcc` with `gcc-arm-embedded`

### Step 2: Test Raspberry Pi with blink code

### Step 3: Run the Jackson drone code

* Clone the repository
```
git clone https://github.com/MotionStudioCornell/JacksonDrone.git
```
* From the **Developer Command Prompt**
```
cd JacksonDrone && cd software
# build directory
mkdir build
# Change to the build directory
cd build
# set pico-sdk path
setx PICO_SDK_PATH "..\..\..\pico-sdk"
# Run CMake
cmake ../src -G "NMake Makefiles" -DPICO_BOARD=pico_w  
# compile
nmake
```

* Files should appear inside build, the main one will be `P3.uf2`

* While holding down the BOOTSEL button, plug the Pico into a USB port. The Pico will appear as a mass storage device in your file navigator.

* Drag-and-drop C:\Users\<username>\Pico\JacksonDrone\software\build\P3.uf2` to the Pico, as you would if you were moving a file to a flash drive.

* The Pico will automatically reboot, and start running the code
