### Control the Optogentic Laser Pattern

The laser pattern in optogenetic is regularly customized among 5–30 Hz frequency and 5–10 ms duration. It was feasible that the ArControl could accurately control and/or record these laser events in a behavioral animal.  

For example, we compose a typical laser pattern for optogenetic. The laser firstly blinks as 20Hz-5ms for 1min, then rests for 4-6min and continues for 5 turns (approximately 30min).

![optolaser_task](https://raw.githubusercontent.com/wiki/chenxinfeng4/ArControl/images/optolaser_task.png)

The schedule can be decomposed to a form named State Machine (below).

![optolaser_form](https://raw.githubusercontent.com/wiki/chenxinfeng4/ArControl/images/optolaser_form.png)

The form can be fulfilled in ArControl Designer as figure below. This demo has been embeded in release version in `ArControl Designer> File > Open in > OptoLaser`, but need s to be resaved when you use it for the first time.

![optolaser_form](https://raw.githubusercontent.com/wiki/chenxinfeng4/ArControl/images/optolaser_layout.png)



### Warning:

This demo program has limitations from the using of "BLINK" (laser blink) function.

1. The  "BLINK" function will err after approximately **70 minutes**. Make sure your whole laser task is with 70 minutes.

2. The  "BLINK" function conflicts with ArControl-Level-3 (it loses the monitoring of inputs when BLINK).


Because BLINK function ultimized the **micros()** from Arduino to insure its < 50μs accurency.

> The function, **micros()**, returns the number of microseconds since the Arduino board began running  the current program. This number will overflow (go back to zero), after approximately **70 minutes**. 