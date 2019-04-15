# Assembly Walkthrough

## Stage 1: Wooden Frame
The wooden frame comprises simply a back board, two side plates and a top bar.  The sides and backboard should leave a space large enough for the pet food bowl shown in the [Component List](https://github.com/RabiyaF/App-PET-ite/wiki/Component-List) to fit between them.  The top bar is simply a 4cm x 6cm plank of wood cut to the same width as the back board.  The dimensions of the boards and the bar are shown below in mm.

![](https://github.com/RabiyaF/App-PET-ite/blob/master/Images/Back_Board_Dimensions.JPG)
![](https://github.com/RabiyaF/App-PET-ite/blob/master/Images/Side_Board_Dimensions.JPG)
![](https://github.com/RabiyaF/App-PET-ite/blob/master/Images/Top_Bar_Dimensions.JPG)

We also introduced a fillet onto all edges of the frame for aesthetic, as well as safety purposes.  These components can then be glued together to form the wooden frame, shown below.  In a previous iteration of the design, screws were used to assemble the frame, however this resulted in the wooden panels splitting and a loss of stability.

![](https://github.com/RabiyaF/App-PET-ite/blob/master/Images/Wooden_Frame_Mk4.JPG)

## Stage 2: Tank Clamps
To create the clamps for the food and water tanks, we cut lengths of rigid PVC tubing of a suitable diameter for the size of our tanks and then created a vertical slot to allow the clamps to expand and then contract around the tanks.  The pipe we used had a diameter of approximately 70mm. 

These clamps were then glued onto the frame as shown in the image below.

![](https://github.com/RabiyaF/App-PET-ite/blob/master/Images/Frame_and_Clamps_Mk4.JPG)

## Stage 3: Water Dispenser System
The water dispenser system consists of the water tank, the bowl and the water level sensor.  Due to cost constraints for the project, the tank is simply an upcycled juice bottle of an appropriate volume that fits into the clamp. The only modification made to the bottle was to add a height stop onto the bottle to ensure that the bottle is placed at the same height every time.  This is important because the height of the bottle determines the level of water in the bowl, and it is desirable that this level remain constant.

The way the dispenser works is that once the water level reaches the nozzle of the tank, the air pressure equalises between the top of the tank and the ambient air pressure, and so the water stops flowing.  The most complicated part of this curent set up is opening the tank to allow the water to be dispensed.  Currently the tank full of water is placed into the clamp and the cap is removed from the nozzle.  This can be a challenge, and can result in spillages.  A potential improvement to this set up could be to improve the design of the cap to make it easier to remove.

The bowl was purchased from the link shown in the [Component List](https://github.com/RabiyaF/App-PET-ite/wiki/Component-List). To the water bowl, the water level sensor was fixed using adhesive.  The final assembly of the water dispenser system is shown below.

![](https://github.com/RabiyaF/App-PET-ite/blob/master/Images/Water_Dispenser_System_Mk4.JPG)

## Stage 4: Food Dispenser System
The food dispenser system has two different subsystems, namely the tank/dispenser sub-system and the bowl/load cell subsystem.  The assembly of both has been broken down below.

### Stage 4.1: Bowl and Load Cell
In order to allow the raspberry pi to control the amount of food being dispensed into the bowl and to alert the user when the tank has run out of food, the mass of food being dispensed into the dowl must be monitored.  To do this, a load cell was affixed to the plastic base holding the bowl and then a "base plate" of balsa wood was attached to the top of the cell, providing a stable platform for the food bowl to rest on as shown below.  The bowl then simply sits on top of this and the load cell measures the change in weight caused by dispensing food.

![](https://github.com/RabiyaF/App-PET-ite/blob/master/Images/Load_Cell_Mk4.JPG)

### Stage 4.2: Tank and Dispenser
Once again, due to the nature of the project, funds were saved by upcycling a cyclindrical container for a popular brand of crisps (it's a Pringles can!).  To allow food to be poured in from one end and dispensed from the other, the bottom of the can had to be cut out.  As we found out to our own misfortune, this can leave sharp edges so please be careful if you are attempting this on your own and ensure that all metallic edges are suitably blunted or crimped to avoid injury.  

From this point, we needed a dispenser mechanism.  The part shown in the image below was designed to fit the container's dimensions and 3D printed.  This is the only part of the project that absolutely required us to have a CAD model of so we have included both the .SLDPRT and the .STL files in the [CAD Repository](https://github.com/RabiyaF/App-PET-ite/tree/master/Solidworks/Mark%203) for anyone interested in creating this themselves.

![](https://github.com/RabiyaF/App-PET-ite/blob/master/Images/Dispenser1.JPG)

Holes were then punched in the food container at an appropriate height for the dispenser, which could then be inserted into the container.  The motor shown in the [Component List](https://github.com/RabiyaF/App-PET-ite/wiki/Component-List) was then inserted through one of the holes in the container into the dispenser mechanism.  We found that the most effective way of making sure the motor shaft fit the dispenser and gripped was to heat the shaft and melt the plastic so that it fit the motor shaft exactly.

To allow the motor to spin the dispenser without spinning itself, it had to be braced onto something.  Wooden braces were created and affixed to the container using a hot glue gun such that the flat sides of the motor fit snugly between them, as shown in the image below.

![](https://github.com/RabiyaF/App-PET-ite/blob/master/Images/Motor_Brace.JPG)

It was at this point that we began to test the dispenser and we realised that food would get jammed between the "spokes" and stop the motor from spinning.  To avoid this we created a funnel that would only allow the food to fall onto one of the dispenser which would then turn away from that side, meaning that the mechanism was less likely to get jammed.  Shown below is a 2D cross section of the set up to give an idea of the relative directions.

![](https://github.com/RabiyaF/App-PET-ite/blob/master/Images/Cross_Section.JPG)

We discovered that food would still occasionally get jammed between the dispenser and the inside of the container.  To avoid this a slot was removed from the container, as shown below, so that food was not able to get stuck, and the motor could rotate freely.  

![](https://github.com/RabiyaF/App-PET-ite/blob/master/Images/Slot_View1.JPG) ![](https://github.com/RabiyaF/App-PET-ite/blob/master/Images/Slot_View2.JPG)

## The Final Assembly
![](https://github.com/RabiyaF/App-PET-ite/blob/master/Images/Full%20Assembly_Mk4.JPG)
![](https://github.com/RabiyaF/App-PET-ite/blob/master/Images/Mk4_Prototype.JPG)

From this point it was a case of testing and debugging the electronics and figuring out the best places to store them.
