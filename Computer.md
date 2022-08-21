while the computer is off you can put items into it to program it,  
it will turnoff once it's done executing, to turn it on give it a redstone signal.  
the stack can only hold 6 numbers any more and the computer will crash  
crashing the computer causes it to explode  

Item instruction | action
---------------| ---
Redstone | adds together last 2 values on the stack
Stick | subtracts last 2 values on the stack
Iron Ingot | compares last two values with > returning 0 when true and -1 when not
Copper Ingot | compares last two values with < returning 0 when true and -1 when not
Lapis Lauzli | divides last 2 values on the stack
Bone | multiplies last 2 values on the stack
Glass Bottle | bitwise & the last 2 values on the stack
Furnace | bitwise ^ the last 2 values on the stack
Redstone Torch | if the last value on the stack is 0 return -1 otherwise returns 0
Torch | if the last 2 values are equal returns 0 otherwise -1
Cobblestone | duplicates the last value on the stack
Gunpowder | removes the last value on the stack
Repeater | takes the last value on the stack and delays computation for that long
Feather | puts the current instruction position onto the stack
Lever | takes the last value off the stack and resumes code execution from that item
Comparator | takes the last value off the stack and skips one instruction if it's not 0
Amethyst Shard | swaps the last 2 values on the stack
Bowl | sets the redstone output to the last value on the stack
Quartz | adds the current redstone value to the stack
Sugar | bitwise shift << a value off the stack to the left by the amount of the last value off the stack
Spider Eye | bitwise shift >> a value off the stack to the right by the amount of the last value off the stack
Blaze Powder | gets the color signals from connected color tubes and adds it to the stack (see Color IO)
Brick | Increase the connected color tubes strength for the relevant colors (see Color IO)
Flint | Lower the connected color tubes strength for the relevant colors (see Color IO)
Paper | takes a color bit and returns the signal strength of the relevant color
Ice | do nothing

## Color IO
dye constants match up with the corresponding integer bit  
so for example a signal of white, orange and light blue would be: 1+2+8 = 11 or 0000000000000001011 in binary

Item constants | val
---------------| ---
Charcoal | -1
Glass | 0
White Dye | 1
White Wool | 1
Orange Dye | 2
Orange Wool | 2
Magenta Dye | 3
Magenta Wool | 4
Light Blue Dye | 4
Yellow Dye | 5
Lime Dye | 6
Pink Dye | 7
Grey Dye | 8
Light blue Wool | 8
Light Grey Dye | 9
Cyan Dye | 10
Purple Dye | 11
Blue Dye | 12
Brown Dye | 13
Green Dye | 14
Red Dye | 15
Black Dye | 16
Yellow Wool | 16
Lime Wool | 32
Pink Wool | 64
Grey Wool | 128
Light Grey Wool | 256
Cyan Wool | 512
Purple Wool | 1024
Blue Wool | 2048
Brows Wool | 4096
Green Wool | 8192
Red Wool | 16384
Black Wool | 32768
