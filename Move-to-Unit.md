This command sends free units of type to move in the direction of a group of units that belongs to the player.

## Stand-alone application

**MovetoUnit** is a simple command that sends a specific type of unit, defined by the parameter `<type>`, to move in direction of another unit (objective). However, the objective is defined as informing if the target is an opponent or an ally (`<target_player>`) and which `<policy>` (see [Policies](https://github.com/santiontanon/microrts/wiki/Attack)) will be used in the guidance process. **MovetoUnit** can be interpreted (composed) as:

### moveToUnit(`<type>`,`<target_player>`,`<policy>`)

In short, you select one `<type>` to define which kind of units will be considered by the command and if these units will move in the direction of an ally or an opponent, using the parameter `<target_player>`. Defined these 2 parameters, you need to select the `<policy>`. This last parameter will guide the units, dynamically, following the instruction provided by the policy. 

## Used in a Loop ([For](https://github.com/santiontanon/microrts/wiki/Loop-Command))

**MovetoUnit** can be used inside of the *for* structure by adding a `<unit>` parameter into the parameter list. It changes the command like the example below:

### moveToUnit(`<type>`,`<target_player>`,`<policy>`,`<unit>`)

When the parameter `<unit>` is sending, the command will try to set up an action to the unit that is iterated by the loop. If any path, in the game, can be found between the `<unit>` and the calculated target, the command won't return any action to the specified unit. 



***

### In code (how to creat one)
`CommandDSL ast_example = new CommandDSL("moveToUnit(Base,Ally,mostHealthy)");`
### By translate method
`ast_example.translate()` --> print in Java console--> `moveToUnit(Base,Ally,mostHealthy)`
### By friendly translate method
`ast_example.friendly_translate()` --> print in Java console--> `moveToUnit(Base,Ally,mostHealthy)`
### By formated Structured DSL Tree Pre-Order Print method
`BuilderDSLTreeSingleton.formatedStructuredDSLTreePreOrderPrint((iNodeDSLTree) ast_example);` --> print in Java console--> `c->moveToUnit(Base,Ally,mostHealthy)`