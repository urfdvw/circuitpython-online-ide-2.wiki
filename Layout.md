## Interface Layout
- **Menu**: This is the horizontal bar located at the very top.
- **Center**: The central part of the interface
    - Containing one or more tab sets.
    - Initially featuring two tab sets, each with a single tab.
- **Borders**: The areas along the left, right, and bottom edges.
    - Each border area is a special kind of tab set.

## Menu
In the menu bar, you have options on the left and indicators on the right
### Options
- CircuitPython Online IDE: Get information of this IDE
- Connect: Connect the IDE to external resources
- Tools: open tabs of different features
- Help: Get help and documentation
### Indicators
- CircuitPy Drive connection indicator
- Serial Port connection indicator
- Backup Folder connection indicator
    - Only visible when connected
- Time
    - Can be turned on/off in "Global" settings


## Tab Management
- Upon startup, four tabs are automatically opened:
    - A folder view tab in the left border.
    - A settings tab in the right border.
    - Navigation and serial console tabs in the center.
- Additional tabs can be added from the menu bar or through the folder view.
- Tabs are closable via the "x" on their label, except for certain system tabs including the folder view, settings, and serial console, which cannot be closed.
- Maximizing a tab set to fill the center area is done by clicking the square icon at the top right corner of a tab set; clicking again reverses the maximization.
- Tabs can be repositioned by dragging:
    - To move a tab, drag its label to another spot within its tab set, to another tab set, or to a border.
    - Dragging a tab to the edge of a tab set can split the set into two separate sets.
- The size of tab sets can be adjusted by dragging the edges of the tabs.
