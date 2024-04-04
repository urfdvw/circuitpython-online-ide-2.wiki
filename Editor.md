- **Editor** Tabs are opened by **Folder View**
- To open **Editor** settings: Settings -> **Editor**

## Code editor <!-- Main Component -->
The CircuitPython Online IDE uses **Ace** as the code editor.
It provides a wide range of coding features.
Please check [here](https://ace.c9.io/) to learn more.

### Keyboard Shortcuts
For basic Code Editor shortcuts,
Please check [Ace Editor Default Keyboard Shortcuts](https://github.com/ajaxorg/ace/wiki/Default-Keyboard-Shortcuts).

CircuitPython related shortcuts are listed below.

*MacOS shortcuts in `()`*

System Related:
- [Ctrl-S] ([Cmd-S]): Save the file
- [Ctrl-Shift-C] ([Ctrl-C]) Send "ctrl-c" signal to the microcontroller
- [Ctrl-Shift-D] ([Ctrl-D]) Send "ctrl-d" signal to the microcontroller

REPL Mode Specific:
- [Ctrl-Enter] ([Cmd-Enter]) RUN the current Cell
    - Cells are multiple lines of codes starting with `#%%`
    - If there is no cell markers, the whole file is a cell
- [Shift-Enter] RUN the current line of code
    - or selected lines of code
- [Alt-Enter] ([Option-Enter]) RUN and REMOVED the current line of code
    - or selected lines of code

## Toolbar

### Title
- Path: The full path of the file. This useful when multiple files have the same name in the working directory.
- **(unsaved changes)** indicator: This indicator will appear when the content of the file is different from the text in the Code Editor.
    This is very common when you are editing the file.
    It can also be caused due to the file changes in the directory outside the IDE.
    - The start icon, ✨,in the tab title is serving the same propose.
- **(deleted)** indicator: This indicator will appear when the opened file is not accessible anymore.
    This might be caused because of file deletion, moving of location or renaming.
    This can also happen when the working directory is missing, such as when microcontroller is unplugged from usb port by accident.

### Buttons

Quick access
- **Save**: Save the file.

Folded in the three dots `⋮`
- **Pop Up**: Make this tab a stand alone window, which is useful when working with multiple monitors.