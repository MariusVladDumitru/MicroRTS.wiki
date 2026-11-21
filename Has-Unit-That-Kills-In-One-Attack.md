This boolean is responsible for evaluating if the Ally player has one unit of a specific type that can kill another unit's (from the opponent) in one shot.

## Stand-alone application
This method returns true if the player controls a unit of `<type>` that is able to kill in a single attack a unit controlled by the opponent. **HasUnitThatKillsInOneAttack** can be interpreted (composed) as:

### HasUnitThatKillsInOneAttack(`<type>`)

## Used in a Loop ([For](https://github.com/santiontanon/microrts/wiki/Loop-Command))

This method returns true if the player controls a unit `<unit>` of `<type>` that is able to kill in a single attack any opponent unit; the method returns false otherwise. Note that if the unit isn't of type `<type>`, then the method also returns false. 
The parameter `<unit>` changes the command like the example below:

### HasUnitThatKillsInOneAttack(`<type>`, `<unit>`)

***
### In code (how to creat one)
`BooleanDSL bool_example = new BooleanDSL("HasUnitThatKillsInOneAttack(Light)");`
### By translate method
`bool_example.translate()` --> print in Java console--> `HasUnitThatKillsInOneAttack(Light)`
### By friendly translate method
`bool_example.friendly_translate()` --> print in Java console--> `HasUnitThatKillsInOneAttack(Light)`
### By formated Structured DSL Tree Pre-Order Print method
`BuilderDSLTreeSingleton.formatedStructuredDSLTreePreOrderPrint((iNodeDSLTree) bool_example);` --> print in Java console--> `b->HasUnitThatKillsInOneAttack(Light)`