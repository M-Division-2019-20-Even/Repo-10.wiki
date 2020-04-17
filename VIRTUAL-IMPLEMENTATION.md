# VIRTUAL IMPLEMENTATION:
---
## Sub-systems:
1. Dough Collector

2. Processing Unit

3. Interface Unit
---
## Sub-system 1 (Dough Collector):

### 3D Model:

![Container](https://user-images.githubusercontent.com/59868781/74884196-9e0ce100-5398-11ea-8014-9ab9a4c66b15.jpg)



---
### Flow Chart:

NOT APPLICABLE

---
### Circuit Diagram:

NOT APPLICABLE

---
### Bill Of Materials:

![Screenshot 2020-02-20 at 9 00 52 AM](https://user-images.githubusercontent.com/59868781/74898503-0e7b2880-53c0-11ea-94ab-f33cfcfca51b.png)


---
## Sub-system 2 (Processing Unit):
### 3D Model:
![SCREW](https://user-images.githubusercontent.com/59868781/74886516-61dc7f00-539e-11ea-9d86-be9a1c8aaa6b.jpg)

![BLADE](https://user-images.githubusercontent.com/59868781/74887915-5b500680-53a2-11ea-9337-87ac361702a5.jpg)

![SLIDER](https://user-images.githubusercontent.com/59868781/74887920-6014ba80-53a2-11ea-9737-8ce506a68584.jpg)

![SUGAR COATING](https://user-images.githubusercontent.com/59868781/74887925-630fab00-53a2-11ea-8890-f55f02f94476.jpg)

![DC Motor](https://user-images.githubusercontent.com/59868781/74887935-6a36b900-53a2-11ea-85ab-5c59b9f01adf.jpg)

---
### Flow Chart:

![Screenshot 2020-02-20 at 5 11 28 AM](https://user-images.githubusercontent.com/59868781/74886944-82590900-539f-11ea-8849-e41f81127afa.png)

---
### Circuit Diagram:
![Screenshot 2020-02-20 at 9 11 21 AM](https://user-images.githubusercontent.com/59868781/74898836-17b8c500-53c1-11ea-9487-28f4f6f5a4b2.png)


---
### Bill Of Materials:

![Screenshot 2020-02-20 at 9 26 34 AM](https://user-images.githubusercontent.com/59868781/74899524-2b652b00-53c3-11ea-90cb-3501c9cc4396.png)


---
## Sub-system 3 (Interface Unit):
### 3D Model:

![IR SENSOR](https://user-images.githubusercontent.com/59868781/74887194-4d00eb00-53a0-11ea-9f4c-7fa5480a984c.jpg)
![LCD SCREEN](https://user-images.githubusercontent.com/59868781/74887203-4f634500-53a0-11ea-9b14-6fc2dafd1386.jpg)

---
### Flow Chart:

![Screenshot 2020-02-20 at 5 20 03 AM](https://user-images.githubusercontent.com/59868781/74887346-af59eb80-53a0-11ea-91d0-dff5aa6a3018.png)

---
### Circuit Diagram:
![WhatsApp Image 2020-02-20 at 9 20 33 AM](https://user-images.githubusercontent.com/59868781/74899658-94e53980-53c3-11ea-99d2-bcc3f528e951.jpeg)


---
### Bill Of Materials:

![Screenshot 2020-02-20 at 9 32 06 AM](https://user-images.githubusercontent.com/59868781/74899809-e8578780-53c3-11ea-91cc-8f3600ad9e95.png)


---

###  Function Specification:
---
|s.no|Function|Specification|
|-|-|-|
|1.|Place to keep the dough|There will be a hopper to place the dough and send it for cutting purpose.|
|2.|Sensing and display| After cutting the dough it will be sensed by the sensor and the number of peda's will be displayed not the screen.|
|3.|Start and Stop button|As the machine is controlled by Arduino and it operates the motor as a part of safety measures we are the using button for on or off/ to control power supply to motor.|
|4.| Sugar Coating|There will be container attached to motor in which sugar is poured and the container will rotate resulting that the peda gets coated.|

###  Interface Specification:
---
Sub-system identified:

1. Dough Collector

2. Processing Unit

3. Interface Unit

|Dough Collector|Processing Unit|Interface Unit|
|-|-|-|
|Materail Interaction|YES|NO |
|Data Interaction| No|No |
|Spatial Interaction| YES|NO |



|Processing Unit|Dough Collector|Interface Unit|
|-|-|-|
|Materail Interaction|YES |NO |
|Data Interaction|NO|YES |
|Spatial Interaction| YES|NO |



|Interface Unit|Dough Collector|Processing Unit|
|-|-|-|
|Materail Interaction|NO |NO |
|Data Interaction|NO | YES|
|Spatial Interaction| NO|NO |




|Dough Collector|Processing Unit|Interface Unit|
|-|-|-|
|Material Interaction|The dough collected is passed to the processing unit. | - |
|Data Interaction| - | - |
|Spatial Interaction| Degree of freedom is 0|Degree of freedom is 0 |



|Processing Unit|Dough Collector|Interface Unit|
|-|-|-|
|Material Interaction|The dough which is collected will be received by the processing unit. | - |
|Data Interaction| - |The number of balls will be counted. |
|Spatial Interaction|Degree of freedom is 0 | Degree of freedom is 0|



|Interface Unit|Dough Collector|Processing Unit|
|-|-|-|
|Material Interaction| - | - |
|Data Interaction| - |The number of balls will be counted and displayed. |
|Spatial Interaction| Degree of freedom is 0| Degree of freedom is 0|



### 3D MODEL:

LINK FOR THE FILES: [ipt.zip](https://github.com/M-Division-2019-20-Even/Repo-10/files/4490972/ipt.zip)
