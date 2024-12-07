1. Install [Visual Studio Code](https://code.visualstudio.com/)
2. Follow the Chapter 3 of [instruction by Raspberry Pi](https://datasheets.raspberrypi.com/pico/getting-started-with-pico.pdf)
-  2.1: Installing Dependencies: 
> * Windows(No action needed)
> * Mac(Run the following Command: **$ xcode-select --install**)

-  2.2: Installing the Extension
> * In the VS Code left sidebar, click fourth icon(four squares with top right square tilted), and search and install Raspberry Pi Pico.
> ![image](https://github.com/user-attachments/assets/48e673ea-3cd4-4f18-a8d1-475764974152)

3. Follow Chapter 4 [instruction by Raspberry Pi](https://datasheets.raspberrypi.com/pico/getting-started-with-pico.pdf) to test "blink" project.
- 3.1: In the VS Code left sidebar, select the Raspberry Pi Pico icon.

- 3.2: Select **New Project from Examples**

- 3.3: In the Name field, select the blink example.

- 3.4: Choose the board type that matches your device. This is written on your Pico board(e.g. Pico W)
> ![image](https://github.com/user-attachments/assets/722d9a45-93b4-40d6-935c-d83f099e5532)


- 3.5: Select **Create** to create the project. This might take a few minutes to download the SDK and the toolchain. VS Code will ask you whether you trust the authors because Pico extension automatically generated the .vscode directory for you. Select **yes**.

- 3.6: If CMake Tools Extension Notification appears, please ignore and close them.

- 3.7: On the left Explorer sidebar(Reading Glasses icon), click blink.c

- 3.8: Click Compile Project.

- 3.9: Hold down the BOOSTEL button on your Pico device while plugging it into your development device(computer).

- 3.9: Click Run Project. If your device LED is blinking twice every second, you have successfully ran the project.


## Troubleshooting
You might run into an error when you press "Run Project." This is because the computer does not detect Pico.

1. If you run into this error, install [Zadig](https://zadig.akeo.ie/). 
2. Select your Pico device(e.g. "RP2 Boot" or "RP2040") from the dropdown box. 
3. Choose "WinUSB" as the driver. Click "Install Driver." Retry running the program
4. If you see LED blinking on your Pico, you are done setting up!