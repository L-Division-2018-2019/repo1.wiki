### Problem Definition:
Design a beach cleaning robot which works on the surface of water and collects different kinds of wastes such as plastics,food waste , crop debris etc and stores in a bin. The weight of the robot should not exceed a weight of 1.5 kg and should cost in the range of Rs 4000-5000. The robot should not be restricted to only one particular direction, instead it should move in all the directions. The robot should be shock proof and should not have any kind of human interference such as disturbing the robot while the robot is working. It should be able to detect the wastes and drag them into the collecting bin whereas undumping the collected waste from the bin should be manual, hence semi-automated. Also, the robot should not have any leakages and must work for 2-3 hours before undumping the waste collected by it.

### Black Box Representation:
![img-20190213-wa0009](https://user-images.githubusercontent.com/46968935/52714334-9d8c7e00-2fbf-11e9-91a2-898270c65a64.jpg)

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

![](https://user-images.githubusercontent.com/46897458/52760703-89d02e80-3036-11e9-8f3b-3ee978b136b2.PNG)

***



## Glass box representation

![](https://user-images.githubusercontent.com/46897458/52759713-eb8e9980-3032-11e9-9901-ae2f38f0edfe.png)
***




### Morphological Chart
<table style="Width:100%">
<tr>
<th>Function</th>
<th>Mean 1</th>
<th>Mean 2</th>
<th>Mean 3</th>
<th>Mean 4</th>
</tr>
<tr>
<th>Moving </th>
<td>Propellers</td>
<td>Pulley</td>
<td>Air Propellers</td>
<td>Automatic Rowing</td>
</tr>
<tr>
<th>Collecting The waste</th>
<td>Conveyor Belt </td>
<td>Collecting plates</td>
<td>Linkage Mechanism</td>
<td>Fishing net</td>
</tr>
<tr>
<th>Storing Waste</th>
<td>Rectangular Bin</td>
<td>Bag or Box</td>
<td>Aluminum mesh</td>
<td>Fishing net</td>
</tr>
<tr>
<th>Detection</th>
<td>IR Sensor</td>
<td></td>
<td></td>
<td></td>
</tr>
</table>

***


## Concepts
### Design 1:
* DC motor
* Dual Propellers
* Conveyor belt to drag in waste
* IR sensor

![img-20190213-wa0033](https://user-images.githubusercontent.com/46968935/52728069-9f186f00-2fdc-11e9-82dc-34f70cb1c65a.jpg)

***

### Design 2:
* DC motor
* Pulleys to move the plates
* Single Propeller
* Collecting waste with the help of Plates

![img-20190213-wa0032](https://user-images.githubusercontent.com/46968935/52727817-08e44900-2fdc-11e9-97c0-0329bff231b5.jpg)
***


### Design 3:
* Air Propellers
* DC motor
* Linkage Mechanism to collect the waste and store it into the waste mesh
![img-20190213-wa0043](https://user-images.githubusercontent.com/46968935/52731483-d2123100-2fe3-11e9-92c6-2789bb1b0362.jpg)
***



### Design 4:
* Single Propeller
* DC motor
* Fishing net used as waste storage bin
![img-20190213-wa0045](https://user-images.githubusercontent.com/46968935/52731485-d2aac780-2fe3-11e9-854e-d24059167e9a.jpg)
***




