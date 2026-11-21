This boolean is responsible by evaluate if the player is located in a specific position in the map.

## Stand-alone application

This method returns true if the player's base is in position `<position>`, which can be either left, right, up, or down, as shown in the image below. **IsPlayerBaseInPosition** can be interpreted (composed) as:

### IsPlayerBaseInPosition(`<position>`)

![Directions](https://github.com/rubensolv/Datasets/blob/6e3b7ba92db86c4afb21a4188d110e81276cd6be/images/IsPlayerInPosition_1.png)

## Used in a Loop ([For](https://github.com/santiontanon/microrts/wiki/Loop-Command))

**IsPlayerBaseInPosition** can appear inside of a loop/if structure, however, the boolean can't receive a unit as a parameter, which means that this boolean will be used always as the stand-alone way.

***
### In code (how to creat one)
`BooleanDSL bool_example = new BooleanDSL("IsPlayerBaseInPosition(Left)");`
### By translate method
`bool_example.translate()` --> print in Java console--> `IsPlayerBaseInPosition(Left)`
### By friendly translate method
`bool_example.friendly_translate()` --> print in Java console--> `IsPlayerBaseInPosition(Left)`
### By formated Structured DSL Tree Pre-Order Print method
`BuilderDSLTreeSingleton.formatedStructuredDSLTreePreOrderPrint((iNodeDSLTree) bool_example);` --> print in Java console--> `b->IsPlayerBaseInPosition(Left)`