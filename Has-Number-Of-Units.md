This boolean is responsible by evaluate if a quantity of units exists in-game.

## Stand-alone application

This method returns true if the player controls `<number>` or more units of the `<type>`; returns false otherwise. 
**HasNumberOfUnits** can be interpreted (composed) as:
### HasNumberOfUnits(`<type>`,`<number>`)

## Used in a Loop ([For](https://github.com/santiontanon/microrts/wiki/Loop-Command))

**HasNumberOfUnits** can appear inside of a loop/if structure, however, the boolean can't receive a unit as a parameter, which means that this boolean will be used always as the stand-alone way.

***
### In code (how to creat one)
`BooleanDSL bool_example = new BooleanDSL("HasNumberOfUnits(Light,1)");`
### By translate method
`bool_example.translate()` --> print in Java console--> `HasNumberOfUnits(Light,1)`
### By friendly translate method
`bool_example.friendly_translate()` --> print in Java console--> `HasNumberOfUnits(Light,1)`
### By formated Structured DSL Tree Pre-Order Print method
`BuilderDSLTreeSingleton.formatedStructuredDSLTreePreOrderPrint((iNodeDSLTree) bool_example);` --> print in Java console--> `b->HasNumberOfUnits(Light,1)`