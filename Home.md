Welcome to the R09521715 & R09521616 \\ICG2021_ProjectA wiki!

# Contents 

***


## **Major Functions**
* Car Model: 

Set up wheel and car body collider, with rigid body physics applied onto the model.  

* Car Motion Behavior:

Set up car motion using parameters:

acceleration, deceleration, wheel rotation, angular acceleration, minimum and maximum velocity 
Calculate car body transformation (translation), wheel local and global rotation. 

![](https://github.com/ASeau/R09521715_Lab3/blob/main/ReportPics/carbehavior.gif)

* Key Board Control:

W,S,A,D keys are used for forward, backward, turning of the forward wheels towards the right and left side of the car respectively. 
Left Shift is used for resetting the forward wheel turning angle. 
Space is used for car braking.  

* Collision Detection [Car]:

Collision2D functions are implemented in 2 categories:
OnTrigger functions and OnCollision functions, which are respectively used for checking boundary conditions(Checkpoint condition fulfilment and successful parking) and calling reactions when entering, staying or leaving a collision event.

* Parking Simulation:
 
Parking check is achieved through checking the condition:
if entity(car object)'s center point is within the bounds of a predetermined box that is center of the parking lot.   
if the condition is fulfilled, then the car's renderer is called to change the color of the car body to green. 
![](https://github.com/ASeau/R09521715_Lab3/blob/main/ReportPics/parking.PNG)


***

## **Additional works** 
* Driver Checking & Spawning:

If the car fulfils the parking condition check (i.e is properly parked), then a driver of the car can be spawned in. This acts as a feedback to the player and a precondition to complete the scenario. Press N to spawn in the driver. 

![](https://github.com/ASeau/R09521715_Lab3/blob/main/ReportPics/spawn.gif)

* Driver Motion Behavior:

The driver is modeled using the same motion behavior minus the wheel acceleration component.  

![](https://github.com/ASeau/R09521715_Lab3/blob/main/ReportPics/drivermotion.gif)

* Collision Detection [Driver]:

The driver is set up using a 2D collider and rigid body motion is applied. Collisions are marked in red using the renderer.material.color change function.

![](https://github.com/ASeau/R09521715_Lab3/blob/main/ReportPics/drivercollision.gif)

![](https://github.com/ASeau/R09521715_Lab3/blob/main/ReportPics/pedcollision.gif)

* Parking Sensor:

The forward and backward car sensors are modelled using the raycast2D function, and given a sensor range to automatically stop the car when the car is within range. The stopped car will change to orange for player feedback. 
 
![](https://github.com/ASeau/R09521715_Lab3/blob/main/ReportPics/sensor10.gif)

![](https://github.com/ASeau/R09521715_Lab3/blob/main/ReportPics/sensorreverse.gif)

* Scene Rendering:

Scene is setup with global and local lights for effect. 
![](https://github.com/ASeau/R09521715_Lab3/blob/main/ReportPics/scenerender.gif)


***


## **Team Work Division and Code snippets** 

_R09521715 **Seau Chen Houng**_: 
* Parking Simulation

![](https://github.com/ASeau/R09521715_Lab3/blob/main/ReportPics/Car%20parking%20simulation.png)

* Parking Sensor

![](https://github.com/ASeau/R09521715_Lab3/blob/main/ReportPics/Car%20sensor.png)

* Scene Rendering

![](https://github.com/ASeau/R09521715_Lab3/blob/main/ReportPics/noscene.PNG)

***

_R09521616 **Jiawen Yu**_:
* Driver Motion Behavior

![](https://github.com/ASeau/R09521715_Lab3/blob/main/ReportPics/Owner%20control.png)

* Collision Detection [Driver]

![](https://github.com/ASeau/R09521715_Lab3/blob/main/ReportPics/Driver%20collision%20Detection.png)

* Driver Checking & Spawning

![](https://github.com/ASeau/R09521715_Lab3/blob/main/ReportPics/Checking%20%26%20Spawning.png)