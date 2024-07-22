Assets without special variables or properties are omitted from this list.

# Decorations
   ### Monitor
   Used to display the area of the game screen captured by a Capture Zone with the same "index" value. Must be in the same room as the Capture Zone in order to function.

   ### Rope Node
   Used for creating ropes. "Start" nodes will check for the nearest "End" node with the same index and create a rope between them. "Regular" nodes behave as both Start and End nodes. By default, rope nodes will only connect to nodes in the same room.
   * Index - Set two nodes to have the same index to create a rope between them.
   * Anchor - When unchecked, the rope can swing freely from this end.
   * Cross Rooms - When checked, allows the node to connect to nodes in other rooms.
   * Length Mult - A rope's length will be multiplied by both the "Length Mult" values of its two nodes.
   * Spark - Periodically create sparks from this end of the rope.

   ### Hanging Lantern
   Essentially a Rope Node (End), which has  a lightbulb attached to the end with a light source.

# Hazards
   ### Camera
   Creates a vision cone which will detect the player.
   * Range - Vision cone distance.
   * Speed - Detection speed.
   * Width - Vision cone width.
   * Variation - Camera angle.

   ### Laser
   Creates a laser that is blocked by solid terrain and platforms. Can be toggled by triggers.
   * Start Active - Toggle whether to start emitting laser.

   ### Pit
   Kill player on contact.
   * Shift Down - When checked, shifts the pit down one meter at runtime.

   ### Spikes
   Kill player on contact. Can be attached to solid platforms.

   ### Spikes (Hidden)
   Start retracted. Pop out and become lethal on player contact. Can be attached to solid platforms.
   * Appear Time - Amount of time between player touching spikes and spikes appearing
   * Retract Time - Amount of time to stay popped out before retracting

   ### Water
   Kill player on contact. Trash objects placed in water will float or have an underwater effect applied to them.
   * Spawn Fish - When checked, spawns fish in water at runtime.
   
# Instances
   ### Apple
   Immediately restores stamina on collection.   
   
   ### Bird
   Player can jump into bird to be lifted vertically. Restores grapple charge and stamina.
   * Stamina - Number of seconds bird can hold player.

   ### Box
   Player can hide in box to avoid detection from Cameras.

   ### Box Spawner
   Spawn Boxes. If Box is destroyed, spawns another.

   ### Catalytic Converter
   Must be collected before player can complete level.
   * Dumpster - Check this box if the converter is in a dumpster room. When the player uses the GPS, it will point to the nearest dumpster.
   
   ### Drone
   Wanders back and forth through the air.
   * Path - Set this value to match that of a set of Path Nodes with the same "Path" value.
   * Node - Designates which Path Node to target first, e.g. the Path Node with matching "Path" and "Index" values.
   * Stationary - Check to have dronestand still.
   ### Key
   Used for unlocking doors.
   * Lock Number - Set key "color." Doors can only be unlocked by keys of the same color.

   ### Orange
   Immediately restores grapple on collection.

   ### Robot
   Wanders back and forth.
   * Stationary - Check to have robot stand still.

     ### Robot (Box)
     Carries a lootbox. Will flee to the nearest roboport if it spots the player.

   ### Spawner (Drone)
   Spawns Drones.
   * Max enemies - If the number of spawned dronesfalls below this number, spawns another.
   * Cooldown - Time between drone spawns.
   * Path - Spawned drones will follow this path.
   * Node - Spawned drones will target this path node first.

   ### Spawner (Robot)
   Spawns robots.
   * Max enemies - If the number of spawned robots falls below this number, spawns another.
   * Cooldown - Time between robot spawns.

# Platforms   
   ### A/C Unit
   Shakes when player lands on it, then falls when player leaves.

   ### Alternating Platform
   Alternates between tangible and intangible when triggered by a Platform Timer.
   * Variation - Changes color
   * Hidden - Whether to start as intangible
   * Group - Index to match with Platform Timer or other trigger

   ### Coin Door
   Solid platforms unlocked by collecting all coins in the room.
   * Timer - Starts counting down on first coin collected. All coins in room will respawn if timer reaches 0.

   ### Counter Platform
   Count decreases when player lands on it. Disappears when count reaches 0.
   * Count - Max count.
   * Timer - How long to wait before respawning.

   ### Conveyor Belt
   Adds velocity to player when player is standing on it.
   * Mag - Magnitude when active (m/s).
   * Active - When checked, the belt starts turned on. Otherwise, starts turned off.
   * Group - Set group to same number as button or trigger that you want to activate the belt.

   ### Crate
   Solid platforms which can have each section individually broken if the player moves into them at sufficient speed.
   * Toughness - Higher value requires player to be moving faster to break it.
   
      ### Crate (Exploding)
      Creates an explosion when destroyed, destroying adjacent crates. Can cause a chain reaction.

      ### Crate (Reinforced)
      Can only be destroyed by crate explosions.

   ### Crumbling Platform
   Will vanish shortly after player contact, then respawn after several seconds.

   ### Door
   Solid platforms unlocked by keys.
   * Lock Number - Set door "color." Doors can only be unlocked by keys of the same color.
   
   ### Duct
   Can be linked with another Duct to teleport the player between them.
   * Index - Set to same value as another Duct to link the two together.   
   * Cross Rooms - Set whether or not to link with Ducts in different rooms   

   ### Dumpster
   Can be linked with a Teleporter to teleport the player when the player enters.
   * Index - Set to same value as a Teleporter to link the two together.

   ### Falling Platform
   Will fall to the ground when the player walks under or clings to it.
   * Start Speed - Starting fall speed (m/s)
   * Max Speed - Max fall speed (m/s)
   * Acceleration - Falling acceleration (m/s^2)

   ### Grapple Point
   Can be attached to solid platforms.

   ### Grapple Point (Flying)
   Follows a path.
   * Path - Set this value to match that of a set of Path Nodes with the same "Path" value.
   * Node - Designates which Path Node to target first, e.g. the Path Node with matching "Path" and "Index" values
   * Mag  - Speed (m/s)

   ### Grapple Point (Orange)
   Instantly restores grapple charge when player connects.

   ### Launch Platform
   Will launch itself towards its paired "Launch Node" on player contact, then return to its original position. Requires a Launch Node to function. Recommended to only have the launch platform move at right angles.
   * Start Speed - Starting launch speed (m/s)
   * Max Speed - Max launch speed (m/s)
   * Acceleration - Launch acceleration (m/s^2) 
   * Node - Set this variable to the same value as a Launch Node's "index" value to target that specific node. If this value is < 0, the platform will target the nearest Launch Node

   ### Lift
   Adds vertical speed to player when player is clinging to it.
   * Mag - Magnitude when active (m/s).
   * Active - When checked, the lift starts turned on. Otherwise, starts turned off.
   * Group - Set group to same number as button or trigger that you want to activate the lift.

   ### Moving Platform
   Move along a set path.
   * Path - Set this value to match that of a set of Path Nodes with the same "Path" value.
   * Node - Designates which Path Node to target first, e.g. the Path Node with matching "Path" and "Index" values
   * Mag  - Platform speed (m/s)

   ### Remote Door
   Solid platforms which move when activated by a button or other trigger.
   * Direction - Direction to open. 
      * 1 - Move upwards
      * 2 - Move left
      * 3 - Move down
      * 4 - Move right
   * Group - Set group to same number as button or trigger that you want to activate the door.

   ### Scissor Lift
   Can be interacted with by the player and moved around. Must be placed within a Lift Zone, which will set the Scissor Lift's bounds.
   * Group - Set group to same number as Lift Remote to make this lift remote controllable

   ### Semisolid Platform
   Allow player to pass through from the bottom.
   
   ### Shopping Cart
   Player can jump in and ride. Destroyed if it hits the ground or a wall.

   ### Shopping Cart Spawner
   Creates Shopping Carts. If the cart it created is destroyed, will spawn another.   

   ### Sinking Platform
   Will sink on player contact, and return to original position while player is not standing on it. Semisolid.

   ### Slippery Platform
   Cannot be climbed or clung to. Have slightly less friction.

   ### Spring
   Bounces player on contact. Can be attached to solid platforms.
   * Bounce Speed - Spring launch speed (m/s)

   ### Tire
   Bounces player upwards on contact if player is falling. Bounce speed scales with player's falling speed on contact.
   * Bounciness - Bounce speed multiplier.
   
   ### Track
   Track for Shopping Carts to drive on.
   * Track (Turn) - Will force cart to face the indicated direction.
   * Track (Boost) - Increases cart speed.
   * Track (Trigger) - Acts as a switch, but only activates when player passes through in a shopping cart

   ### Vent
   Blows air pushing player upward.
   * Fan Speed - Controls upward velocity.
   * Fan Distance - Controls how far from the vent the air should extend (meters). 
   
   ### Windup Platform
   Descends when player lands on it. Once it reaches the bottom of its path, will launch back up to the top. Will set its top and bottom bounds to be the positions of the two nearest Windup Nodes.
   * Resistance - Multiplier for deceleration.
   * Speed - Multiplier for how fast to move when player lands.
 
   ### Zipline Node
   Creates a zipline between itself and another Zipline Node.
   * Index - Set two nodes to matching values to create a zipline between them.
   * Cross Rooms - Toggle whether to connect to nodes outside the room.
# Triggers
   ### Button
   Activates on player contact, triggering any linked assets. Can be attached to solid platforms.
   * Group - Button will trigger any assets that have the same "Group" value.
   * Cooldown - Amount of time before button pops up and can be pressed again (seconds).
   * Trigger On Pop - When checked, the button will trigger assets when it pops up. Can be used to create timed remote doors, for example.
   
   ### Camera Ignore
   Prevents camera from transitioning while player is in contact. Useful for preventing repeated camera transitions in an area with repeated walljumps, for example.  

   ### Capture Zone
   Captures the area of the game screen within its bounding box. This can then be displayed on a Monitor with the same "index" value. Note that the capture zone and monitor must be in the same room to function. One capture zone can be linked to multiple monitors.   

   ### Checkpoint
   When the player passes through, sets a checkpoint for respawning on death or restart. Player will be spawned at the top center of the trigger, so keep this free of any obstacles.
   
   ### Darkness Trigger
   Use to set the level's darkness level when the player passes through a specific side. Set to -1 for default darkness.

   ### Enemy Face
   Causes an enemy to face a specific direction on contact.

   ### Enemy Stop
   Causes an enemy to stop moving on contact.

   ### Enemy Turn
   Causes an enemy to turn around on contact.

   ### Fishing Spot
   Allows player to cast their fishing rod when standing in it.
   
   ### Lift Remote
   Allows the player to remotely control a scissor lift
   * Group - set to the same number as a scissor lift to connect the lift to the remote.

   ### Lift Zone
   Sets the boundaries for any scissor lift placed inside.   

   ### Path Node
   Used to create paths for platforms, enemies, etc. To create a path, place multiple path nodes with the same "Path" value. Then, set the "Index" value in the order you want the nodes to be visited, with 0 being the first node.
   * Loop - By default, when an asset reaches the end of a path, it will reverse direction and go back along the path. Check the "Loop" variable to make it instead travel to the first node in the path and go in a continuous loop.   

   ### Platform Timer
   Will toggle platforms in its "Toggle Group" on a regular interval. Can be toggled.
   * Cross Rooms - Whether to affect platforms outside the room.
   * Group - Index for its own group (e.g. for being toggled by other triggers)
   * Cycle - Set to >0 to cycle through different variations and only toggle platforms matching that number. Only applicable to Alternating Platforms.
   * Toggle Group - Index of platforms to toggle.

   ### Settings
   Place in a level to configure various aspects of the level. Recommended to always place one in each level.
   * Background - Change this value to set the level's background
     * 1 - Dump (Sunny)
     * 2 - Dump (Overcast)
     * 3 - Dump (Raining)
     * 4 - Dump (Random)
     * 5 - Grass (Sunny)
     * 6 - Grass (Overcast)
     * 7 - Grass (Raining)
     * 8 - Grass (Random)
   * BG Offset - Set the starting x offset for the cranes / radio towers in the background. Set to -1 for random
   * Gold Time / Silver Time / Bronze Time - Set medal times (seconds)
   * Darkness - Set default darkness level. 0 = no darkness, 1 = complete darkness
   * Cam OOB - When unchecked, if the player is not in the bounds of any room, the game will show a "magnifying glass" view of the player. If checked, the camera will pan to outside the bounds of the room.
   * Seamless - If checked, the camera will no longer be clamped to the boundaries of the player's current room. Gets rid of room transitions.

   ### Soft Ceiling
   * Prevents player from climbing or walljumping while inside its bounds.

   ### Teleporter
   Teleports a player to a teleporter with the same index, including dumpsters.

   ### Truck
   Serves as the end of the level.

   ### Warning
   Trigger's a cutscene reminding the player to find the catalytic converter or other collectibles. Use to prevent player from being softlocked by passing a point of no return.