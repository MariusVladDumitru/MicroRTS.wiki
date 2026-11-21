To create an AST without the method, as presented in [How to create an AST](https://github.com/santiontanon/microrts/wiki/how-create-ast), there are two ways:
### Method 1: Creating by hand

line 1.         ` EmptyDSL empty = new EmptyDSL();` <br>
line 2.         `CommandDSL c1 = new CommandDSL("harvest(1)");        ` <br>
line 3.         `CommandDSL c2 = new CommandDSL("train(Worker,50,EnemyDir)");` <br>
line 4.         `CommandDSL c3 = new CommandDSL("attack(Worker,closest)");` <br>
line 5.         `BooleanDSL b1 = new BooleanDSL("HaveUnitsToDistantToEnemy(Worker,3)");` <br>
line 6.         `CDSL C1 = new CDSL(c1);` <br>
line 7.         `CDSL C2 = new CDSL(c2);` <br>
line 8.         `CDSL C3 = new CDSL(c3);` <br>
line 9.         `S5DSL S5 = new S5DSL(b1);` <br>
line 10.         `S2DSL S2 = new S2DSL(S5, C3);` <br>
line 11.         `S1DSL S13 = new S1DSL(S2, new S1DSL(empty));` <br>
line 12.         `S1DSL S12 = new S1DSL(C2, S13);` <br>
line 13.         `iDSL root = new S1DSL(C1, S12);` <be>

### Method 2: Using a translator
One of the collaborators, [Tassiana](https://github.com/Tathy), developed a class that converts a textual AST( produced by translate() method) to an iDSL. 
`iDSL example = new TradutorDSL("build(Barrack,1,Up) train(Ranged,10,Right) attack(Ranged,closest) train(Worker,3,EnemyDir) for(u) (if(!HaveEnemiesinUnitsRange(Heavy,u)) then(moveaway(Ranged,u) harvest(2,u) moveToUnit(Worker,Enemy,lessHealthy,u) moveaway(Heavy,u))) if(!HaveQtdUnitsHarversting(3)) then(moveToUnit(Ranged,Enemy,strongest) moveToUnit(Ranged,Ally,strongest) attack(Worker,strongest) train(Heavy,1,Right)) else(build(Barrack,1,Up) moveToUnit(Heavy,Enemy,farthest))").getAST(); `