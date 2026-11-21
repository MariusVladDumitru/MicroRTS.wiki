One important piece of information, about how the framework work, consists of script execution and how the script is executed. 
To explain the execution process, see this script:

### `harvest(1) train(Workers,100,EnemyDir) attack(Worker,closest)`

This example describes a simple Worker Rush strategy. This textual presentation shown above uses the print method called **translate** (see [Print AST](https://github.com/santiontanon/microrts/wiki/print-ast) for complementary information). Below, there is a code version to create the same structure using the AST scheme:

line 1. `CommandDSL p1 = new CommandDSL("harvest(1)");        ` <br>
line 2. `CommandDSL p2 = new CommandDSL("train(Worker,100,EnemyDir)");`<br>
line 3. `CommandDSL p3 = new CommandDSL("attack(Worker,closest)");        `<br>
line 4. `CDSL C = new CDSL(p1, new CDSL(p2, new CDSL(p3)));`<br>
line 5. `S1DSL root = new S1DSL(C);`<be>

The script composed in the picture above has 3 commands: Harvest, Train, and Attack. In normal conditions, these commands are executed as the scheme suggests in an 8x8 map:

![Flow 1](https://raw.githubusercontent.com/rubensolv/Datasets/master/images/how_ex_2_simply.png)

Let's imagine a situation where the map doesn't have any resources to be harvested. The execution of the script will be as follow:

![Flow 2](https://raw.githubusercontent.com/rubensolv/Datasets/master/images/how_ex_3_simpy.png)

These two examples introduce how the scripts are executed by the framework.