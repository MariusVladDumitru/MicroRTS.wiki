Similar to [Action Functions (C's)](https://github.com/santiontanon/microrts/wiki/Action-Functions), Boolean Functions (B's) representing Boolean expressions. B's return a Boolean value for a given state of the game. For example, terminal b1 could be a B that returns true if the agent is waiting to collect resources (because the access is blocked) and false otherwise.

Boolean Functions allow composing `If` evaluations. In short, you will use these boolean functions to complete the structure:
### IF (``<boolean>``)

There are two types of booleans, one is focused on Allies units and another focused on Enemies units.

* [Ally Units](Ally-Units)
    * [Has Number Of Units](Has-Number-Of-Units)
    * [Has Number Of Workers Harvesting](Has-Number-Of-Workers-Harvesting)
    * [Has Unit That Kills In One Attack](Has-Unit-That-Kills-In-One-Attack)
    * [Has Unit In Opponent Range](Has-Unit-In-Opponent-Range)
    * [Has Unit Within Distance From Opponent](Has-Unit-Within-Distance-From-Opponent)
    * [Has Number Of Units Attacking](Has-Number-Of-Units-Attacking)
    * [Is Player Base In Position](Is-Player-Base-In-Position)
* [Enemy Units](Enemy-Units)
    * [Opponent Has Number Of Units](Opponent-Has-Number-Of-Units)
    * [Opponent Has Unit That Kills In One Attack](Opponent-Has-Unit-That-Kills-In-One-Attack)
    * [Opponent Has Unit In Player Range](Opponent-Has-Unit-In-Player-Range)

For more information and examples, please, see [Conditional If](https://github.com/santiontanon/microrts/wiki/Examples-If).