# First by function:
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

# Prototype using images.

# Module sizes:
 * Since we want technical modules for power cables, rails and corridors - they have to be the smallest unit - single square
 * Power, rails and corridors all have own layers, i.e. can go on top of each other
 * Big modules vs medium modules
   * 2x vs 4x this makes large connector size 4 compatible with 2 connectors of medium size

# Z Dimensions of module
 * 0
 * 1
 * 2 Max
Actually, we can have one module with multiple levels!

# Module connectors:
 * Power
 * Rails/pneumatic tube/monorail?
 * Corridors
 * Weld connection
 * Bolt connection

May be instead of corridors, power and rail connection points, we define type of edge:
 * Dead
 * Power only
 * Power and corridors
 * Power, corridors and rails

Weld vs Bolt connections can be defined by modules type:
 * Weld is only for large modules, and you need 3 points of contact minimum.
 * Just like with functional connections:
   * Dead
   * Bolt-able edge
   * Weldable edge, bolt-able edge.
 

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

# Rail function:
Connecting guns to ammo depots.
They do not have to form one network.
Ammo depots have supply rate and guns have consumption rate and buffer, they basically never match 1 to 1.
More like 2 to 3 or 3 to 5.

# Power function
Connect generators to consumer modules.
Lack of power in consumer modules does not prevent them from function, instead causes them to be manually manned.
They do not have to form one network.
Power has no buffers.
Power generators do not match 1 to 1 with consumers.

# Fuel pipes
If we have power and rail connections, it's wired that we do not have fuel pipe connections.
We really do not want to force one network rule.
And "supply vs consumption" rate will not work as balancing rule.
We can simply ignore fact that fuel form different networks...
Or we can track how much fuel is available in each network.
Can you move fuel between networks? Only on fuel stations? Only when landed.
