# Quick Start Guide

## Set up
- Connect your CircuitPython-supported microcontroller board with your computer via a USB cable.
- **Open the [CircuitPython online IDE](https://urfdvw.github.io/CircuitPython-online-IDE2/).** in supported browser (Chrome, Edge ...)
    - In the middle of the IDE you will see a tab called "Navigation". We will follow the steps there.
- If you never installed CircuitPython on this microcontroller, please click on "Step 0. Install CircuitPython" and follow the guide there to install or upgrade CircuitPython.
    - The microcontroller will show up as a USB drive on your computer's file system
- Click on "Step 1. Open CircuitPy Drive", in the popup file explorer, navigate to the root of your microcontroller directory, then click on 'open folder'.
    - Click on the "allow" button to grant the IDE file editing permissions.
    - note, you should open the microcontroller drive as a whole instead of sub-folders or any single file.
    - You should be able to see the files in the microcontroller on the left panel called "Folder View".
- Click on "Step 2. Connect to Serial Port", select your microcontroller, then click on "connect"
    - You will see some system information and running results on the right side tab called "Serial Console"
- You have finished the setup process for now, you can safely close the "Navigation" tab.
    - You can reopen the Navigation tab by Menu bar -> Tools -> Navigation.

## Edit and run script
Once you finish the setup above, the default mode is 'Script mode', which will run the code saved in the microcontroller. To switch back to 'Script mode' from 'REPL' mode (where you see `>>>`, will discuss in the next section), Click on the `CTRL-D` button on the "serial Console" tab.

- In "Folder View" (The left panel), click on the file you want to edit.
    - "code.py" is the main python file serves as the entry point of all code. You will need to edit it in most of the time.
    - You will see an Editor tab shows up
        - You can drag the tabs around to re arrange them
- Once you are done with code editing, click on "Save" button in the Editor tab on the top right corner.
    - This will trigger CircuitPython to soft reboot and run the changed code
    - You will see running results in the "Serial Console" tab
    - You can also use the "Serial Console" tab to send data to the microcontroller if you have `input()` in your code.
- Once you are done with the project, make sure you saved everything and close the Online IDE safely
    - Your saved code will run on the microcontroller once it is connected to power source like phone charger or battery.

## RELP

REPL (Read-Evaluate-Print loop) is a coding mode where you can interact with the microcontroller in real-time. In this mode, you send one or multiple lines of code instead of a whole script to the microcontroller. This code piece is run immediately after the microcontroller receives it, and the result is going to show up after it is finished. The microcontroller will be on halt until you send the next piece of code. While scripts are used as deliverables, REPL mode is often used for quick testing and debugging.

- Click on the `CTRL-C` button on the UI to start the REPL mode.
    - You might need to click more than one time. Stop until you see `>>>` in the terminal.
- Write one or multiple lines of code in the bottom section of the "Serial Console" tab.
    - When writing multiple lines, use `Shift-Enter` to create a new line
- Click on "Send" button in the bottom right corner of the "Serial Console" tab, or hit `Enter` on the keyboard after typing to send the code snippet to the microcontroller.
- When typing code, use the keyboard button `Up` and `Down` to recall command history.