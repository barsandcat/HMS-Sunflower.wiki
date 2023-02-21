First by function:
* Gun
	* Missile
		* Small
			* Turret
			* Static
		* Large
			* Turret
			* Static
	* 140
		* Static heavy armored
		* Static medium armored
		* Turret light armored
	* 30
		* Turret heavy armored
		* Turret medium armored
		* Turret light armored
* Engine
	* Jet
	* Turboprop
	* Static
	* Dynamic
* Search lights
* Power generator
* Radiator
* Hatch
* Landing gear
* Fuel tank
* Quarters
* Ammo storage
* Regular storage

Prototype using images.

Module sizes:
 * Since we want technical modules for power cables, rails and corridors - they have to be the smallest unit - single square
 * Power, rails and corridors all have own layers, i.e. can go on top of each other
 * Big modules vs medium modules
  * 2x vs 4x this makes large connector size 4 compatible with 2 connectors of medium size

 * May be instead of corridors, power and rail connection poits, we define dead edges - solid surfaces that can not be crossed. Like obstructed by heavy machinery?
 * Or even better type of edge:
  * Dead
  * Power only
  * Power and corridors
  * Power, corridors and rails

Module connectors:
 * Power
 * Rails/pneumatic tube/monorail?
 * Corridors
 * Weld connection
 * Bolt connection
All connectors can occupy same single square edge?
 * Large connection have to be large... Other wise you will be able to shift large modules and connect them by lip... Which is bad?
Weld is just a shiny polished edge.
Bolting is easy - bolts sticking out
Corridors - just ad door.
Power - two connectors.

B P D/R P B
=========
Rail vs corridors?
Options:
 * Rails are next to doors
   * Visually challenging - when rotating module they will not align
   * Well, rotating will have drastic effects on internals of module... We may need to have generic solution any way
 * Rails separate, doors separate
   * May be unnecessary difficult to work with.
   * Just have move connections? 
	
