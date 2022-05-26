# Thanks for using Fuel Tool! 
## Here's the basics.
### Setup
Run the game once to generate the file `custom_fuels.json` in the config folder. Close the game, then you can edit it.   
### Adding a fuel   
`{   
"item.minecraft.stone_sword":200   
}`   
The above example sets a stone sword to burn for 200 ticks, or 10 seconds, which will smelt exactly one item.   
![Screenshot 2022-05-26 184420](https://user-images.githubusercontent.com/90773155/170600966-65b02d92-e9e6-4490-b53f-182c89e48d4f.png)

### Adding a fuel that has a block form   
`{   
"block.minecraft.stone":200   
}`   
The above example sets stone to burn for 200 ticks. If an item can come as a block, you must list it as a block.

### Removing a fuel   
`{   
"item.minecraft.coal":0   
}`   
The above example stops coal from being used as fuel. It cannot even be inserted into the furnace fuel slot anymore.   

### [IMPORTANT] Adding multiple fuels   
`{   
"item.minecraft.diamond":200,   
"block.minecraft.cobblestone":400   
}`   
**By JSON convention, multiple items must be separated by a comma.**   
You can optionally separate it by new lines as well.