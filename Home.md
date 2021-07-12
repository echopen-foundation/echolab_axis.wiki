# echʘlab Axis

<p align="center"><img src="/echopen-foundation/echolab_axis/blob/main/look@me.jpg" alt="Project picture" width="50%" /></p>

## Project purpose

The aim of this project is to realize a linear axis to move a target in a tank.
This will allow, for example, to repeat measurements of echo amplitude fields in the axis of a transducer.
We will try to have the lowest possible costs and to use components easily accessible in the market.
Nevertheless, the accuracy of the axis should remain sufficient to obtain good quality measurements.

## Design
We used [Freecad](https://www.freecadweb.org/) software to design the components. Only 4 distinct components are needed:

|       |       |       |       |
| :---: | :---: | :---: | :---: |
| ![Foot](/echopen-foundation/echolab_axis/blob/main/docs/img/EL-axis_bd_foot.png) | ![Bracket](/echopen-foundation/echolab_axis/blob/main/docs/img/EL-axis_bd_bracket.png) | ![Carriage](/echopen-foundation/echolab_axis/blob/main/docs/img/EL-axis_bd_carriage.png) | ![Socket](/echopen-foundation/echolab_axis/blob/main/docs/img/EL-axis_bd_socket.png) |
| Foot | Bracket |  Carriage | Socket |

Some points to note:
* The parts are designed to be easily manufactured with our [MSLA Resin 3D Printer](https://github.com/echopen-foundation/echolab_home/wiki/Msla3dPrinter) : minimize the volume of resin needed and try to keep the thickness of the material constant (here 2mm) to limit the deformation of the parts during the curing process.
* All assemblies are made by clamping with 3mm wire/nuts.
* The feet are cross V-shaped to be able to be wedged on walls in both directions and even on corners.
* The slides are made of plastic bearing on aluminum tube because of the low forces.
* A second tube can be clamped on the carriage which will be useful as a plunger if we want to move a target vertically in the tank.
* The carriage is equipped with two nuts that must be adjusted to limit the backlash on the threaded rod while avoiding significant friction.
* Caution, it may be necessary to remake the socket depending on the gear at the output of the motor.

## Buy
Toutes les pièces sont faciles à se procurer:
* 6mm threaded rod
* 5 nuts of 6mm
* 2 ball bearings of 6-13mm with shoulder.
* 6-4mm aluminum tube
* 8 screws of 3x10mm and 8 nuts of 3mm
* 2 screws 3x25mm and 6 nuts 3mm
* 1 Two-phase four-wire 35MM stepper motor 7.5 degree (ex https://www.aliexpress.com/item/4000892066188.html?spm=a2g0s.9042311.0.0.27426c37nSG4M6)

Quantities will be adjusted according to the desired dimensions.

## Make
|      |     |
| ---: | --- |
| ![Printing plate](/echopen-foundation/echolab_axis/blob/main/docs/img/all_plate.png) | The Chitubox production files are provided in the folder (https://github.com/echopen-foundation/echolab_axis/tree/main/mechanics/build) but depending on your experience it may be necessary to configure them yourself. |
| After a couple of hours. | ![Printing plate](/echopen-foundation/echolab_axis/blob/main/docs/img/20210104_174108.jpg) |
| ![Parts](/echopen-foundation/echolab_axis/blob/main/docs/img/20210104_191659.jpg) | Parts after cleaning and UV curation. |
| It may be necessary to use a 6mm tap if the socket does not screw well on the threaded rod. | ![Tap](/echopen-foundation/echolab_axis/blob/main/docs/img/20210104_192833.jpg) |
| ![Parts](/echopen-foundation/echolab_axis/blob/main/docs/img/20210105_104152.jpg) | Ready for assembly. |

## Mount

|      |     |
| ---: | --- |
| ![Ball bearing](/echopen-foundation/echolab_axis/blob/main/docs/img/20210105_111332.jpg) | Insert the bearings into the brackets. |
| Detail of the motor assembly. | ![Motor assembly](/echopen-foundation/echolab_axis/blob/main/docs/img/20210330_141629.jpg) |
| ![Carriage](/echopen-foundation/echolab_axis/blob/main/docs/img/20210105_161853.jpg) | Carriage detail. |
| As long as the bracket is clamped to the tube, the two nuts and the tightening of the threaded rod are not mandatory. | ![Rear bracket](/echopen-foundation/echolab_axis/blob/main/docs/img/20210105_161847.jpg) |
| ![Axis on tank](/echopen-foundation/echolab_axis/blob/main/docs/img/20210105_161826.jpg) | View in situation on a small tank sufficient to make simple experiments. |
| Detail of a foot. | ![Foot](/echopen-foundation/echolab_axis/blob/main/docs/img/20210105_161929.jpg) |

## Use

To test or use the axis, you can drive the stepper with a simple stepper tester like [DC 5-12V Stepping Motor Drive Control Board](https://www.aliexpress.com/item/32968468817.html?spm=a2g0s.9042311.0.0.27424c4drg9E47) or connect it directly with [echOlab_box](/echopen-foundation/echolab_box/wiki)
<p align="center"><img src="/echopen-foundation/echolab_axis/blob/main/docs/img/loop.gif" alt="Motion" width="50%" /></p>

## improvements

Although this version is already working properly, we can see some ways to improve:
* The threaded rod which is rarely straight generates a disturbing movement of the carriage. The carriage should be guided isostatically on two tubes and the threaded rod should only be responsible for the forward/backward movement.
* The V-shape of the feet causes instability when the distance between the feet is not exactly the same as the distance between the walls. A flat shape with a lateral limit stop would be preferable.
* It would be interesting to anticipate the need to connect 2 axes between them: a vertical one on which would be the transducer and a horizontal one on which would be the target.
* It would be interesting to integrate one or two electrical end stops.

---


