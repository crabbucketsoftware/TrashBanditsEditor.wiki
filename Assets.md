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

   ### Slippery Platform
   Cannot be climbed or clinged to. Have slightly less friction.

   ### Door
   Solid platforms unlocked by keys.
   * Lock Number - Set door "color." Doors can only be unlocked by keys of the same color.

   ### Coin Door
   Solid platforms unlocked by collecting all coins in the room.
   * Timer - Starts counting down on first coin collected. All coins in room will respawn if timer reaches 0.
   * Airborne - If checked, all coins will respawn if player touches ground.

   ### Remote Door
   Solid platforms which move when activated by a button or other trigger.
   * Direction - Direction to open. 
      * 1 - Move upwards
      * 2 - Move left
      * 3 - Move down
      * 4 - Move right
   * Group - Set group to same number as button or trigger that you want to activate the door.
   
   ### Crate
   Solid platforms which can have each section individually broken if the player moves into them at sufficient speed.
   * Toughness - Higher value requires player to be moving faster to break it.
   
      ### Crate (Exploding)
      Creates an explosion when destroyed, destroying adjacent crates. Can cause a chain reaction.

      ### Crate (Reinforced)
      Can only be destroyed by crate explosions.

   ### Dumpster
   Can be linked with a Teleporter to teleport the player when the player enters.
   * Index - Set to same value as a Teleporter to link the two together.
   
   ### Vent
   Blows air pushing player upward.
   * Fan Speed - Controls upward velocity.
   * Fan Distance - Controls how far from the vent the air should go (meters).

   ### Conveyor Belt
   Adds velocity to player when player is standing on it.
   * Mag - Magnitude when active (m/s).
   * Active - When checked, the belt starts turned on. Otherwise, starts turned off.
   * Group - Set group to same number as button or trigger that you want to activate the belt.

   ### Lift
   Adds vertical speed to player when player is clinging to it.
   * Mag - Magnitude when active (m/s).
   * Active - When checked, the lift starts turned on. Otherwise, starts turned off.
   * Group - Set group to same number as button or trigger that you want to activate the lift.

   ### Grapple Point
   Can be attached to solid platforms.

   ### Grapple Point (Orange)
   Instantly restores grapple charge when player connects.

   ### Grapple Point (Flying)
   Follows a path.
   * Path - Set this value to match that of a set of Path Nodes with the same "Path" value.
   * Node - Designates which Path Node to target first, e.g. the Path Node with matching "Path" and "Index" values
   * Mag  - Speed (m/s)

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