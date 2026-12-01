# in-class-activities
## Devlogs
### W1
If I move the camera from the child of the cat, the cat runs away without the camera.
https://jakeleaps11.itch.io/kitty
### W2
1. The RGB values are floats because they can be decimals, so they need the extra precision.
2. Bounce can be an int because bounces are a whole number, you can't half bounce.
3. Syntax error, it's a reminder to NEVER FORGET THE SEMICOLON

### W3
Dialogue would probably be a string (the return), the character happiness/relationship levels would be a float, and if there's a right/wrong answer that would be a boolean.
Second one would be a float between 0 and 1. 
Third would be a float for the tempo of the player beat, output/return would be a boolean.

Classes are like recipes, and Components are the dishes themselves. Member variables are like the flavors of the dishes, and methods are side effects of eating the dish.

The balls get extremely bright because they are being multiplied on, so each time it's scaling up multiplicatively rather than additively.

### W4
1. The ball and the cat need a rigidbody as they need gravity and to hit each other, and the goal needs the box checked to make sure the score can be updated (Table 5)
2. I was unable to get the time to work. In the future I need to figure out how to get the text to be inserted and converted to the right type, or how to change time away from a float.

### W5
1. The transform member variable is needed to know the start position of the deer as well as where it needs to end.
2. The Start() method
3. Start() is setting the target of the NavMeshAgent as well as having a time for the deer to begin moving.

### W7
I found the General C# Resources and part of the Math: https://docs.google.com/document/d/1Fxju-gH8z3KSIUe_cAsdHcYuC53D5640jN2wh0G2C0s/edit?tab=t.0

1. MonoBehavior, a SerializeField float for speed
2. Public methods to start the chase, using Start() 
3. Method should move the bats toward the player

### W8
1. The old code was basing the forward and backward off of the Vector rather than transforming it.

### W10
Basically I plan on making my rarity system in an Enum, where I have Common, Uncommon, and Rare. Each one will have a point value assigned that can go onto the total, and can be linked to certain color boxes that correlate to the rarity. As well, the VFX might change based on the rarity of the box hit (?). (My diagram is very rugged)
[Rarity Diagram.pdf](https://github.com/user-attachments/files/35651289/Rarity.Diagram.pdf)


In Class Work Done:
- Set up the enum rarities (vs a list)
- Fixed an animation error I had with the cat landing and not properly touching the ground (was NOT an isGrounded error)
- Started messing with VFX, got a better understanding (I think)

## Open-Source Assets
### W1
- Animals: https://assetstore.unity.com/packages/3d/characters/animals/animals-free-animated-low-poly-3d-models-260727 
- Low-poly environment: https://assetstore.unity.com/packages/3d/environments/landscapes/low-poly-simple-nature-pack-162153 
