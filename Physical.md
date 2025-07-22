# Foundation
## Astronomical
Astronomical is an artifact added to the mod to calculate the motion of celestial bodies.
It has the following properties.
1. Name (Used for player interaction)
2. ID (Internal differentiation)
3. Type (Internal differentiation)
4. Compute (Decide whether or not to exert gravitational pull on other celestial bodies)
5. Position (physical quantity)
6. Mass (physical quantity)
7. Velocity (physical quantity)
8. Tag (Other data storage)

## Force
Force is a quantity that acts on a celestial body that changes the laws of its motion.
It is stored in a collection inside the celestial body.

# Simulation
The mod uses the AstronomicalPool to store the Astronomical Pool in each world, and each world that needs to be simulated has only one AstronomicalPool, and the Astronomical in the simulation will affect each other and change the future of the other.

The simulation of the AstronomicalPool throughout the game runs on a single thread, and the ticks per second and the time of the simulation in units can be customized in the configuration file.

The client will also perform simulations, and the simulation here runs in the client's game moment, mainly used to predict future astronomical motion patterns, due to various errors, it cannot accurately simulate the real motion path in the future.

# Physical
All Astronomical movements follow classical mechanics.
A Astronomical with a compute set to True will exert a gravitational pull on other Astronomicals, and its value is estimated by the gravitational formula, pointing to this Astronomical.
