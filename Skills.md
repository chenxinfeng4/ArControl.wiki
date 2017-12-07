### Avoid : Parameters value "`0`"-- special purposed

Avoid to use `0` as the value of parameter in `ArControl Designer`.

![parameters 0](https://raw.githubusercontent.com/wiki/chenxinfeng4/ArControl/images/Parameter_0.png)



### Skills: Parameters value support Variables

Global Variables are defined in `Edit > Var Assignment`, dynamicly refreshed in `doVar` or `whenVar`, sharable among States, and practicable for parameter value replacement.

![](https://raw.githubusercontent.com/wiki/chenxinfeng4/ArControl/images/Global_Var.png)

### How to: Choose language of ArControl

ArControl now merely supports `简体中文` and `English` languages.  Swithing language by -- `ArControl Designer > File > Profile > Language`, `ArControl设计师 > 文件 > 选项 > 语言`.

### How to:  Regard the "whenPin" INx as HIGH or LOW voltage.

Typical sensors reflect resting-status at LOW, and activating-status at HIGH voltage. However, some sensors are opposite coded. Open `Arcontrol Designer > File > Profile > Input signal as`, choose the proper option and it works for all **INx** .

### How to: Start a task immediately or by Hardware-Trigger

A task is commonly triggered by `ArControl Recorder > START` button. However, the task can triggered from other style.  Open `ArControl Designer > File > Profile > "Start" Model`. There are `immediately`, `Trigger by Hardware (pin_11_HIGH)`, `Trigger by: Software (serial communicate)`, `Trigger by: Software or Hardware`.

### How to: Timer-Stop a task

A task is stopped typically from 1. `ArControl Recorder > STOP` button; 2. The task has finished its' schedule (terminates at`C0` or `CxS0`). In addition, you can set a **Timer-Stop** from the `ArControl Recorder > Timer window` .

![Timer-Stop](https://raw.githubusercontent.com/wiki/chenxinfeng4/ArControl/images/Timer-Stop.png)

### How to: Use Arduino IDE to run a task

You can use the `ArControl Designer`, as well as `Arduino IDE` to run a task. Open the `Arduino IDE > Serial Monitor`, choose the `250,000 baund` and send the character `b`.
![Letter-b](https://raw.githubusercontent.com/wiki/chenxinfeng4/ArControl/images/letter_b.png)