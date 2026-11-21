This boolean is responsible by evaluate if there is a specific (or more) quantity of units harvesting.


## Stand-alone application
This boolean returns true if the player has `<number>` or more workers harvesting resources. 
**HasNumberOfWorkersHarvesting** can be interpreted (composed) as:

### HasNumberOfWorkersHarvesting(`<number>`)

## Used in a Loop ([For](https://github.com/santiontanon/microrts/wiki/Loop-Command))

**HasNumberOfWorkersHarvesting** can appear inside of a loop/if structure, however, the boolean can't receive a unit as a parameter, which means that this boolean will be used always as the stand-alone way.

***
### In code (how to creat one)
`BooleanDSL bool_example = new BooleanDSL("HasNumberOfWorkersHarvesting(1)");`
### By translate method
`bool_example.translate()` --> print in Java console--> `HasNumberOfWorkersHarvesting(1)`
### By friendly translate method
`bool_example.friendly_translate()` --> print in Java console--> `HasNumberOfWorkersHarvesting(1)`
### By formated Structured DSL Tree Pre-Order Print method
`BuilderDSLTreeSingleton.formatedStructuredDSLTreePreOrderPrint((iNodeDSLTree) bool_example);` --> print in Java console--> `b->HasNumberOfWorkersHarvesting(1)`