- The **Serial Console** tab is open on startup.
    - Drag the label to move the tab to other tab sets or borders.
- To open **Serial Console** settings: Settings -> Serial Console
- To connect to the serial port, please follow "Step 2" in the **Navigation** Tab.
- To connect to the serial port directly: Menu -> Connect -> Serial Port

## Toolbar
The top bar in the Serial Console tab is the toolbar

### Serial Title
Serial Title shows the status of CircuitPython
- Only work for CircuitPython 8 and above.
- For 7 and below, no title will show up

### Buttons

Quick Access:
- **CTRL-C**: Send "ctrl-c" signal to the microcontroller.
- **CTRL-D**: Send "ctrl-d" signal to the microcontroller.


Folded in the Three Dots `⋮`:
- **Clear**: Clear received serial data displayed in the console
- **Download Log**: Download all received data including cleared data.

## Received data
The big middle session shows data received from the microcontroller via the serial port. you cannot interact with this section at the moment. It will auto scroll when you received more lines of data if you are scrolled to the bottom already.

## Send data
The bottom section in the serial console tab is used to send data/code to microcontroller.

### Keyboard shortcuts
- [Ctrl-Shift-C] ([Ctrl-C]): Send "ctrl-c" signal to the microcontroller.
- [Ctrl-Shift-D] ([Ctrl-D]): Send "ctrl-d" signal to the microcontroller.
- [Enter]: Newline in the editor
- [Shift-Enter]: Send code.
- [Up] (when cursor at the first line in the editor): recall early history
- [Down] (when cursor at the last line in the editor): recall later history

Note
- For more help and options, please see the **Serial Console** settings in the **Settings** tab.
- Keyboard shortcuts are only effective when the send data editor is active.

## How to use

- For how to use REPL (Read-Evaluate-Print Loop) in Serial Console, please check [[Quick Start|Quick Start#REPL]]
- If you want to send raw data to microcontroller when it is running code with serial communication, `input()` for example, it is suggested to change the 'Send mode' setting to "text" in the **Settings** tab.