Any assets without special variables or properties are omitted from this list.

# Platforms
   ### Semisolid Platform
   Allow player to pass through from the bottom.

   ### Falling Platform
   Will fall to the ground when the player walks under or clings to it.
   * Start Speed - Starting fall speed (m/s)
   * Max Speed - Max fall speed (m/s)
   * Acceleration - Falling acceleration (m/s^2)

   ### Launch Platform
   Will launch itself towards the end of its path on player contact, then return to its original position. 
   * Start Speed - Starting launch speed (m/s)
   * Max Speed - Max launch speed (m/s)
   * Acceleration - Launch acceleration (m/s^2) 
   * Node - Set this variable to the same value as a Launch Node's "index" value to target that specific node. If this value is < 0, the platform will target the nearest Launch Node

   ### Crumbling Platform
   Will vanish shortly after player contact, then respawn after several seconds.

   ### Sinking Platform
   Will sink on player contact, and return to original position while player is not standing on it. Semisolid.

   ### Moving Platform
   Move along a set path.
   * Path - Set this value to match that of a set of Path Nodes with the same "Path" value.
   * Node - Designates which Path Node to target first, e.g. the Path Node with matching "Path" and "Index" values
   * Mag  - Platform speed (m/s)

   ### Spring
   Bounces player on contact. Can be attached to solid platforms.
   * Bounce Speed - Spring launch speed (m/s)

   ### Tire
   Bounces player upwards on contact if player is falling. Bounce speed scales with player's falling speed on contact.
   * Bounciness - Bounce speed multiplier

   
# Hazards
   ### Spikes
   Kill player on contact. Can be attached to solid platforms.

   ### Spikes (Hidden)
   Start retracted. Pop out and become lethal on player contact. Can be attached to solid platforms.
   * Appear Time - Amount of time between player touching spikes and spikes appearing
   * Retract Time - Amount of time to stay popped out before retracting

   ### Pit
   Kill player on contact.
   * Shift Down - When checked, shifts the pit down one meter at runtime

   ### Water
   Kill player on contact. Trash objects placed in water will float or have an underwater effect applied to them.
   * Spawn Fish - When checked, spawns fish in water at runtime.