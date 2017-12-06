## 1. The Finished Product of PCB

---

You're recommended to construct  the `ArControl_PCB/mainboard_V2` as below. You can use it to monitor **INs** and control **OUTs**  through the identical **Connecters**. 

The **shopping list** , in `ArControl_ShoppingList`, is directly available in *China*.  Though it's cheap and easy, this type of **Electric Relay** ("Ingenex 1703D H3MB-052D") may be inaccessible outside *China*. Still, it could be replaced, such as "Kyoto Electric KF0602D DC-to-DC Solid State Relay" in Amazon.

![demo1](https://raw.githubusercontent.com/wiki/chenxinfeng4/ArControl/images/demo1.jpg)

> Construction of the ArControl PCB (mainboard_V2).





## 2. Discriminate LEDs and Resistors

---

Be careful that the prints of LEDs and Resisitors are quite similar.

![demo2](https://raw.githubusercontent.com/wiki/chenxinfeng4/ArControl/images/demo2.jpg)

> The front view and the back view of PCB. The colored rect-lines are specified for LED or Resistor.





## 3. Server Board

---

The Server Board, in `ArControl_PCB/serverboard`, is a simple hub that makes long connecting easier. However, since its function has been intergrated into the Main Board, the Server Board is not essential.

![demo3](https://raw.githubusercontent.com/wiki/chenxinfeng4/ArControl/images/demo3.jpg)

> View of Server Board.





## 4. Device Connector

---

The input and output devices are marked as *IN 1-6* and *OUT 1-8*, where they are identically managed managed through ArControl Software and powered by the **Device Connectors**.

![demo4](https://raw.githubusercontent.com/wiki/chenxinfeng4/ArControl/images/demo4.jpg)

> Structure of Device Connector.