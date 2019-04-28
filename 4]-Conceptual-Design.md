### Problem Definition:
Design a beach cleaning robot which works on the surface of water and collects different kinds of wastes such as plastics, crop debris etc and stores in a bin. The robot should not exceed a weight of 3 kg and should cost in the range of Rs 4000-5000. The robot should not be restricted to only one particular direction, instead it should move in all the directions. It should be able to detect the wastes and drag them into the collecting bin whereas undumping the collected waste from the bin should be manual. The robot should not have any leakages(For Wastes collected) 

### Black Box Representation:
![](https://user-images.githubusercontent.com/46897458/52848117-f4b35f80-3133-11e9-88f7-274f87343f1e.png)

## **Input**

**Energy**: Energy is in the form of electrical energy which is being supplied to the motors.
 
**Data**: The input data can be in the form of Signals to move the boat in a particular direction.

**Material**: Waste that has to be collected is a form of materialistic input
 
## **Output**

**Energy**: The output energy is in the form of kinetic energy which helps the boat to move forward. Energy may also be used to do some mechanical work. 

**Data**: The output data may be in the form of a beep which indicates that the storage bin is full.

**Material**: Materialistic output is in the form of waste collected. 
***


## **List of main functions:**
 
**Direction**: The robot should not be restricted to only one particular direction. It should be able to move in all the directions instructed by the user.

**Detection**: It should detect the wastes automatically

**Waste picking mechanism:** It should be able to detect and drag the wastes in the collecting bin.

**Waste loading mechanism**:The waste should be loaded into the bin.
***


## User Interaction-System Behavior table

<table style="Width:100%">
<tr>
<th>Steps</th>
<th>User Functions</th>
<th>System Behavior</th>
</tr>
<tr>
<tr>
<th></th>
<th>Direction</th>
<th></th>
</tr>
<td>i</td>
<td>Instruct the Robot</td>
<td>Accept the instructions given by the user </td>
<tr>
<td>ii<td>
<td>Move in that particular direction</td>
</tr>
<tr>
<td>
<th>Detection</th>
<td>
</tr>
<tr>
<td>i</td>
<td></td>
<td>Detect all kind of wastes (such as plastic bags and bottles) </td>
</tr>
<tr>
<td>
<th>Waste Picking Mechanism</th>
<td>
</tr><tr>
<td>i</td>
<td><td>Detect the waste and drag it into the collecting bin
</tr>
<tr><td><th>Waste Loading Mechanism</th><td></tr>
<tr><td>i<td><td>The Robot should drag and load the waste into the waste storage bin</tr>
<tr><td><th>Indication<td></tr>
<tr><td>i<td><td>Indicate the user by giving a beep sound when the waste storage bin is full </tr>
<tr><td>ii<td>Unload the collected waste from the bin<td></td></tr>
</table>

##  Functional Tree

![](https://user-images.githubusercontent.com/46897458/52866932-bd5da680-3165-11e9-8254-c80494951113.PNG)



## Glass box representation

![tempsnip](https://user-images.githubusercontent.com/46897458/56863288-41d46d00-69d2-11e9-9dea-fa48d61022f6.png)
***




### Morphological Chart

![morpho](https://user-images.githubusercontent.com/46968935/56863152-8fe87100-69d0-11e9-8a10-8f71e37f11d4.png)

***


## Concepts
### Design 1:
* DC motor
* Dual Propellers
* Conveyor belt to drag in waste
* IR sensor

![new doc 2019-02-17 20 25 46_2](https://user-images.githubusercontent.com/46968935/52914987-9bdef500-32f4-11e9-9b8b-4d0d9bbd8457.jpg)


***

### Design 2:
* DC motor
* Pulleys to move the plates
* Single Propeller
* Collecting waste with the help of Plates

![new doc 2019-02-17 20 25 46_1](https://user-images.githubusercontent.com/46968935/52914998-c5981c00-32f4-11e9-9347-cd8d0708861b.jpg)

***


### Design 3:
* Air Propellers
* DC motor
* Linkage Mechanism to collect the waste and store it into the waste mesh
![new doc 2019-02-17 20 25 46_3](https://user-images.githubusercontent.com/46968935/52915008-e06a9080-32f4-11e9-9ab7-94230b21b28c.jpg)

***



### Design 4:
* Single Propeller
* DC motor
* Fishing net used as waste storage bin
![new doc 2019-02-17 20 25 46_4](https://user-images.githubusercontent.com/46968935/52915017-fd06c880-32f4-11e9-99d9-5b3123abbff9.jpg)

***




