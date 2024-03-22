# Plot (Raw)

To use the plot feature in CircuitPython Online IDE,
Click on Menu -> Tools -> Plot.
This will open the Plot tab.

You will need to write CircuitPython code to print data through `print()` function.
These data will show up in [[Serial Console]] first.
The Plot tab is responsible for convert these data into plot.

How to use plot
- You need to start the plot by **print out** `startplot: xname y1name y2name ...`, separated by space.
    - In python, this is done by `print("startplot:", "xname", "y1name", "y2name")`.
    - no space allowed in the names, use `_` instead.
- Plot data should immediately follow the start line in the **serial output**. Each line should contain the data of one timestep, `xdata y1data y2data ...`, separated by space.
    - In python, this is done by `print(xdata, y1data, y2data)`, where `xdata` and alike are `int` or `float` variables.
- Plot configurations can be changed in [[Settings]] under "Plot".
    - Check "Use first column as x-axis" to use the first dimension as the x-axis.
        Otherwise, all dimensions of the data are considered as paralleled y-axes,
        and the x-axis on the figure is going to be the index.
    - Choose whether or not you want to truncate the data to only keep the most recent n data point
- Plot can be real-time if you open the plot tab while the data is developing.

Example of plot code

```python
"""
CircuitPython Online IDE Plot example
Select/unselect "Use first column as x-axis" to see the difference.
"""
import math
from time import sleep, monotonic

time_start = monotonic()
# 'startplot:' is the start indicator
# column names separated by `,` in `print()`, no space in names.
print('startplot:', 't*cos(t)', 't*sin(t)')
for i in range(100):
    sleep(0.1)
    t = monotonic() - time_start
    # print the data for plotting
    # column separated by `,` in `print()`
    print(t*math.cos(t), t*math.sin(t))
```
