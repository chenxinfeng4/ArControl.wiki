## Compare Board V2 and Board V3
|   |Board V2|Board V3|
| ------------ | ------------ | ------------ |
|Arduino board   |UNO v3 | Nano|
|Input number|  6 | 6  |
|Output number| 8 | 8  |
|Output switchs   |  Yes | Yes  |
|Input/Output indicators  | Yes | Yes |
|Working indicator | Yes  | Yes  |
|Input switchs   | No  | Yes  |
|Output voltage pulldown   |  No | {{Yes}}<sup>1</sup>|
|Small size   |  No | {{Yes}}  |
|Power indicator   | No  | {{Yes}}  |
|Time accurate   | {{Great}}<sup>2</sup>  | So-so  |
|Output 12V   | {{Yes}}  | No  |
|Arduino board burn off   | {{Hard}}<sup>3</sup>   | Easy  |
|Input/Output hot plug   | {{Yes}}<sup>3</sup>   | No  |

> Note 1: The voltage pulldown is usefull for optogentics laser control.
>
> Note 2: The UNO board has a faster clock than the Nano. Be careful that the Uno has deviation ±2sec/1hour, and the Nano is ±5sec/1hour according to different product batch.
>
> Note 3: The Nano doesn't have a fuse to protect accidental short circuit. The Nano board is very fragile and easily burn off. Keep some Nano in reserve and NERVER pluging-in/off ANY input/output devices untill power off the Nano board on Board V3.

---
## Construct Board V3
Board V3 is a tiny one with new features.

<img src="https://github.com/chenxinfeng4/ArControl/raw/PCB/BoardV3/images/boardv3.jpeg" height="500" width="800"/>

---

## Construct Board V2

You're recommended to construct  the `ArControl_PCB/mainboard_V2` as below. You can use it to monitor **INs** and control **OUTs**  through the identical **Connecters**. 

The **shopping list** , in `ArControl_ShoppingList`, is directly available in *China*.  Though it's cheap and easy, this type of **Electric Relay** ("Ingenex 1703D H3MB-052D") may be inaccessible outside *China*. Still, it could be replaced, such as "Kyoto Electric KF0602D DC-to-DC Solid State Relay" in Amazon.

![demo1](https://raw.githubusercontent.com/wiki/chenxinfeng4/ArControl/images/demo1.jpg)

> Construction of the ArControl PCB (mainboard_V2).





**Discriminate LEDs and Resistors**

---

Be careful that the prints of LEDs and Resisitors are quite similar.

![demo2](https://raw.githubusercontent.com/wiki/chenxinfeng4/ArControl/images/demo2.jpg)

> The front view and the back view of PCB. The colored rect-lines are specified for LED or Resistor.


