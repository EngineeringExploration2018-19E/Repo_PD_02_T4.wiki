# Problem Definition

Design a device which draws the given pattern on a paper. The device should be remote controlled. The device should be portable and efficient. The device should be user friendly and the cost should not exceed Rs 4000. The device should not weigh more than 1kg and it should complete each given task within 3 minutes. The device should have a power back-up to run. The end of the process should be indicated to the user.

## Write Use-case diagram to represent the above system

      
   ![use case]( https://github.com/EngineeringExploration2018-19E/plane-drawing-robot/blob/master/usecase.PNG?raw=true)

## Functional Structure

| Use Case | Sub function list |
 | -- | ---- |
|initiation | 1. Switch on the device | 
|            | 2. Switch off the device |
| Communication | 1.Enter the design |
|                |2.Movement of the device |
|                | 3.Indicate the end of process |
| Loading process | 1.Insert the paper |
|                  | 2.Sense the paper |
|                  | 3.Start the process of drawing |

## List the Inputs, Outputs of the system and represent black box model.

| Input | Output |
|-------|---------|
| Energy(power) | Work |
| Data(pattern) | Drawing |
| Material(paper) | Paper |

## Black Box
![black box](https://github.com/EngineeringExploration2018-19E/plane-drawing-robot/blob/master/blackbox.PNG?raw=true)

## Glass box representation of the above system

![glass box](https://github.com/EngineeringExploration2018-19E/plane-drawing-robot/blob/master/IMG_20180923_235556.jpg?raw=true)

## Complete the morphological chart by exploring the other alternative means of achieving the subfunctions.

![means](https://github.com/EngineeringExploration2018-19E/plane-drawing-robot/blob/master/means.PNG?raw=true)

## Conceptual Models

## Concept 1.

Mcar drawbot
![mcar1](https://github.com/EngineeringExploration2018-19E/plane-drawing-robot/blob/master/mcar1.PNG?raw=true)
![mcar2](https://github.com/EngineeringExploration2018-19E/plane-drawing-robot/blob/master/mcar2.PNG?raw=true)

Mcar is a three or two wheeled robot which contains two stepper motor drive wheels & ball caster wheel. It can draw its own movement tracks on flat surface. Installing a chalk instead of a pen, it can draw on the floor.

## Concept 2.

Mscara drawbot.

![mscara](https://github.com/EngineeringExploration2018-19E/plane-drawing-robot/blob/master/mscara1.PNG?raw=true)

Mscara is a SCARA (selective compliance articulated robot arm) driven by stepper motors. Adding a pen on mscara, it can draw pictures on a flat surface. You can also turn mscara into a desktop laser engraver replacing the pen with a laser diode.  

## Concept 3.

Mspider drawbot.

![mspider](https://github.com/EngineeringExploration2018-19E/plane-drawing-robot/blob/master/mspider1.PNG?raw=true)

Mspider is a drawing robot which can draw on a wall or on a white board. Two stepper motors control the movement of mspider through strings. Theoretically, its drawing range can be expanded by increasing the length of the string.    

## Concept 4.

Artbot

![artbot](https://github.com/EngineeringExploration2018-19E/plane-drawing-robot/blob/master/artbot1.PNG?raw=true)

Artbot is a flexible programmable drawing machine. Control over its procedural action is exclusively exposed through its tactile hardware interface. It includes both an open source hardware device and an open source software API.



