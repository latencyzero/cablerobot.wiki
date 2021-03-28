# Building a Cable Robot Simulator

![](https://i.imgur.com/SHHFAa0.png)

Inspired by the [MPI CableRobot Simulator](https://www.youtube.com/watch?v=cJCsomGwdk0).

### Known:

* 6-DOF sim
* Eight cable each tensioned “up to 1.4 tons.” I assume metric tons. I don't know if that's the peak tension or less. Will have to do some math. Accelerations of platform up to 1.5 g.
* 348 kW across eight motors (43.5 kW each). Where the fuck do I find these? ABB/Baldor?
* “The entire safety technology, the hardware as well as the software were designed as such that the simulator cannot crash even if there have been programming errors.”

![](https://i.imgur.com/3gGMfSu.png)

* VR system on board (I'll use a Valve Index, or maybe that Pixma? 8K headset)
* 80 kg CF frame ([this source](https://www.youtube.com/watch?v=RddxaGk36NA) says 265 lb (120 kg)).

* [This 360° video](https://www.youtube.com/watch?v=ihoEf5YgKiE) shows cable configuration, states 470 HP (350 kW).

![](https://i.imgur.com/uAqenqe.png)
![](https://i.imgur.com/ZMRXpyU.png)

* Platform is an icosahedron (“very light carbon fiber platform”).

![](https://i.imgur.com/aGRhEDC.png)
![](https://i.imgur.com/ncHC0gM.png)

* Frame mass: 80 kg
* Room dimensions: 5 m x 8 m x 5 m

More info:

* 45 kW 3-phase motors seem to be about $3k each
* A 364T NEMA frame size is 18.5" (470 mm) in diameter
* 45 kW inverters seem to be about $3k each
* A suitable space and frame is a big unknown
* Need brakes
* Need winch drum
* Gear reduction?
* A 470 mm diameter winch drum has a (roughly) 210 mm torque arm. 1.4 t of tension is 13730 N. 14000 N • 0.47 m = 6580 Nm torque. Is that peak?

## Proof-of-concept Model

To prove this out, I’d like to build a model from Teknic xxSK servos and 8020. I also want to build a software simulation of it.

### Simulation

A software simulation should allow calculating static and dynamic loads in any part of the system, as well as providing a development platform for motion algorithms.

## Links

* https://www.youtube.com/watch?v=7HNAL8ZKdyM
* https://www.youtube.com/watch?v=0LWx_Y9DKPc
* https://www.youtube.com/watch?v=CSl_-WrrDAw
* https://www.rapidtables.com/calc/electric/kW_to_Amp_Calculator.html
* https://www.baldor.com/catalog/IDCRPM28604
* https://www.baldorvip.com/Product/InfoPacketExternal/?id=IDCRPM28604
* https://www.nasa.gov/simlabs/vms/technical-details
* https://www.mathworks.com/products/simmechanics.html (I'd rather write it from scratch for fun, but it might be too much reinventing the wheel, even using SceneKit's physics.)

### CASPR—This Is Promising!

* https://www.youtube.com/watch?v=SkqohQCAgII
* https://www.youtube.com/watch?v=b_24t_j1uQo
* https://github.com/darwinlau/CASPR
* https://ieeexplore.ieee.org/document/7759465