1. Install [Visual Studio Code](https://code.visualstudio.com/)
2. Follow the Chapter 3 of [instruction by Raspberry Pi](https://datasheets.raspberrypi.com/pico/getting-started-with-pico.pdf)
-  2.1 Installing Dependencies: 
Windows(No action needed)
Mac(Run the following Command: $ xcode-select --install)

-  2.2 Installing the Extension
On VS code, click fourth icon(four squares with top right square tilted) on the left column, and search and install Raspberry Pi Pico.
![image](https://github.com/user-attachments/assets/3839e4e5-2152-496b-89bc-27a704f8b0da)

3. Follow Chapter 4 [instruction by Raspberry Pi](https://datasheets.raspberrypi.com/pico/getting-started-with-pico.pdf) to test "blink" project. If you see LED blinking on your Pico, you are done setting up!


## Troubleshooting
You might run into an error when you press "Run Project." This is because the computer does not detect Pico.

If you run into this error, install [Zadig](https://zadig.akeo.ie/). Select your Pico device(e.g. "RP2 Boot" or "RP2040") from the dropdown box. Choose "WinUSB" as the driver. Click "Install Driver." Retry running the program; if you see LED blinking on your Pico, you are done setting up!