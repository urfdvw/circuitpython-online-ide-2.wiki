You will need to write CircuitPython code to print data through the `print()` function.
This data will first show up in the [[Serial Console]].
The Plot tab is responsible for converting this data into a plot.

## How to use
- To use the plot feature in the CircuitPython Online IDE, click on Menu -> Tools -> Plot.
    - This will open the Plot tab.
- You need to start the plot by **printing** `startplot: xname y1name y2name ...`, separated by space.
    - In CircuitPython, this is done by `print("startplot:", "xname", "y1name", "y2name")`.
    - No space is allowed in the names; use `_` instead.
- Plot data should immediately follow the start line in the **serial output**. Each line should contain the data for one timestep, `xdata y1data y2data ...`, separated by space.
    - In Python, this is done by `print(xdata, y1data, y2data)`, where `xdata` and similar variables are `int` or `float`.
- Plot configurations can be changed in [[Settings]] under "Plot".
    - Check "Use first column as x-axis" to use the first dimension as the x-axis.
        Otherwise, all dimensions of the data are considered parallel y-axes,
        and the x-axis on the figure will be the index.
    - Choose whether or not you want to truncate the data to only keep the most recent n data points.
- The plot can be real-time if you open the plot tab while the data is being developed.

## Example of plot code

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
