This Mod allows you to modify the Config or use DataPack to change the game and tracks.
Below is an analysis of the Config section.

vs_orbit_config.toml:
[Gravitation]
	gravitational_constant = 6.676E-11
As the name suggests, modify the gravitational constant throughout the entire game.

Next is the analysis of the DataPack.
If you want to use DataPack to modify or add a orbit of a dimension, your data pack should have the following structure.

    <Your DataPack Name>/
    ├── pack.mcmeta
    ├── pack.png          
    └── data/              
        └── vs_orbit/       
            └── orbit_data/
                ├── XXX.json 
                └── ···.json

Among them, XXX is the string following the dimension ID after the colon.
The format of the orbit data is as follows:

``gaia_bh_1.json``

    {
      "planet_data": {
        "BH1 B": {
          "mass": 0,
          "astronomical_compute": true,
          "pos": [60000, 900, -300],
          "speed": [0, 0, 0],
          "rotating_shaft": [0.0, 0.3978, 0.9175],
          "rotating_cycle": 32400
        },
        "Gaia BH1": {
          "mass": 1.91e+20,
          "astronomical_compute": true,
          "pos": [45000, 1200, 85000],
          "speed": [0, 0, 0],
          "rotating_shaft": [0.0, 0.9999, 0.0124],
          "rotating_cycle": 0
        },
        "Dark Earth": {
          "mass": 0,
          "astronomical_compute": true,
          "pos": [35000, 470, 35000],
          "speed": [0, 0, 0],
          "rotating_shaft": [0.0, 0.9175, -0.3978],
          "rotating_cycle": 1800
        }
      }
    }

Among them, the name of the block similar to BH1 B is the value of the "object_name" field for this celestial body in Cosmos.
The mass field represents the mass of celestial bodies.
Setting astronomical_compute to False can prevent gravitational influence on other celestial bodies.
The order of pos and speed is xyz.
The rotating_shaft is a three-dimensional unit vector describing the planet's axis of rotation, in the order of xyz.
rotating_cycle is the rotation period, measured in seconds.

