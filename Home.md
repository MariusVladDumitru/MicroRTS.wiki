# This is a fork
This wiki is a fork of the original MicroRTS wiki.  
The original wiki is available at [https://github.com/Farama-Foundation/MicroRTS/wiki](https://github.com/Farama-Foundation/MicroRTS/wiki)  
The original wiki github repo is available at [https://github.com/Farama-Foundation/MicroRTS.wiki.git](https://github.com/Farama-Foundation/MicroRTS.wiki.git). You can git clone this repository.
```shell
git clone https://github.com/Farama-Foundation/MicroRTS.wiki.git
```
The original MicroRTS repo is available at [https://github.com/Farama-Foundation/MicroRTS](https://github.com/Farama-Foundation/MicroRTS). You can git clone this repository.
```shell
git clone https://github.com/Farama-Foundation/MicroRTS.git
```

## Introduction

microRTS is a very simple Java implementation of an RTS game designed to test AI techniques. The motivation to create microRTS was to be able to test simple AI techniques without having to invest the high development time that is required to start working with Wargus or Starcraft using BWAPI. Also, for some AI techniques, one needs to know the exact details of the transition function used in the game, which is not available for some of those games.

In its default configuration, microRTS is deterministic, fully-observable and real-time (i.e. players can issue actions simultaneously, and actions are durative). However, the game can be configured to be non-deterministic or partially observable. I created it for testing, in particular, game-tree search techniques such as Monte Carlo search algorithms.

Although microRTS is designed to run without the need for a visualization (since it is not meant to be for a human to play, but for AIs), it comes with a simple visualization panel that can be used to see games in real-time. Here's a screenshot of a game in progress:

![microRTS](https://lh5.googleusercontent.com/-aek_r8p5sHQ/UCOVTVp85-I/AAAAAAAAArQ/kRqzeajYYwE/s512/microRTS.png)

The image shows some of the features of microRTS (more details in the GameDefinition page): the game map is a grid (that can have walls), all the units are 1x1 tiles big. The green boxes are resources, the white/grey squares are buildings, and the circles are moving units. The screenshot shows a scripted LightRush AI (that implements a quick melee unit rush) against a random AI, that just executes actions at random (as can be seen, since it simply trained a collection of workers and moved them to random places).

Maps can be defined directly in code, or using xml files.