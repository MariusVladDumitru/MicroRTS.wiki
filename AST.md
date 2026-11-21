The framework uses an abstract syntax tree (AST) to represent the scripts and follows the DSL presented in the [SynPros](https://github.com/santiontanon/microrts/wiki/Synthesis-of-Programmatic-Strategies-Framework---SynProS). This representation allows some advantages to the framework. Above there is a textual representation of the script:
`if(!HaveQtdEnemiesbyType(Ranged,5)) then(train(Worker,8,Right) moveToUnit(Light,Ally,mostHealthy) build(Barrack,1,Down)) else(moveToUnit(Worker,Enemy,closest) harvest(2)) for(u) (if(HaveQtdUnitsHarversting(5)) then(attack(Worker,farthest,u) attack(Light,farthest,u)) attack(Heavy,farthest,u) train(Worker,1,Up) (e))`. <br>
This script is represented by our AST as: <br>
`S1` <br>
`│  ├──S2 - if(!HaveQtdEnemiesbyType(Ranged,5))` <br>
`│  │  ├──C` <br>
`│  │  │  ├──C` <br>
`│  │  │  │  ├──C` <br>
`│  │  │  │  │  └──c->build(Barrack,1,Down) ` <br>
`│  │  │  │  └──c->moveToUnit(Light,Ally,mostHealthy) ` <br>
`│  │  │  └──c->train(Worker,8,Right) ` <br>
`│  │  └──C` <br>
`│  │  │  ├──C` <br>
`│  │  │  │  └──c->harvest(2) ` <br>
`│  │  │  └──c->moveToUnit(Worker,Enemy,closest) ` <br>
`│  └──S1` <br>
`│  │  └──S3 - for` <br>
`│  │  │  └──S4` <br>
`│  │  │  │  ├──S2 - if(HaveQtdUnitsHarversting(5))` <br>
`│  │  │  │  │  └──C` <br>
`│  │  │  │  │  │  ├──C` <br>
`│  │  │  │  │  │  │  └──c->attack(Light,farthest,u) ` <br>
`│  │  │  │  │  │  └──c->attack(Worker,farthest,u) ` <br>
`│  │  │  │  └──S4` <br>
`│  │  │  │  │  └──C` <br>
`│  │  │  │  │  │  ├──C` <br>
`│  │  │  │  │  │  │  ├──C` <br>
`│  │  │  │  │  │  │  │  └──empty` <br>
`│  │  │  │  │  │  │  └──c->train(Worker,1,Up) ` <br>
`│  │  │  │  │  │  └──c->attack(Heavy,farthest,u)` <br>