## [Project Home](https://github.com/Pommesritter/TownyPlots/blob/master/README.md#townyplots) | **Wiki** | [Issues and Bugs](https://github.com/Pommesritter/TownyPlots/issues) |  [Development Status](https://github.com/Pommesritter/TownyPlots/projects) | [Downloads](https://github.com/Pommesritter/TownyPlots/tree/master/downloads)

---

### [Home](https://github.com/Pommesritter/TownyPlots/wiki/Wiki-Home) | [Buildings](https://github.com/Pommesritter/TownyPlots/wiki/buildings) | [Commands and Permissions](https://github.com/Pommesritter/TownyPlots/wiki/Commands-and-Permissions) | Config

***
Config V 0.2b

```

lumberhut:

  levels:
    '1':
      WOOD: 100
```
> 'level':  
materialRequiredForLevel:countRequiredForLevel  
This is always required to achieve the level

```

  basicProducingTime: 40
```
> Time, in sec, which a lumberhut will need to gather one log
```
  producingTimeLevelStep: 3.5
```
> Time, in seconds, a lumberhut will take less to gain a log per level
```
  lowestY: 40

  highestY: 100

  yRelative: 10
```
> Used in the next 2 settings
```
  highestYRelativeToFloor: true

  lowestYRelativeToFloor: true
```
> Whether the level block scan y-bounds are relative to the highest Y-block 
```
  townPostfixRequired: Settlement
```
> Ignore, will be removed
 ```
sheepfarm:
  levels:
    '1':
      WOOD: 120
  basicProducingTime: 40
  producingTimeLevelStep: 8.0
```
> Like lumberhut
```
  sheepsPerLevel: 5
```
> Sheeps required to produce a levels bonus wool (See "buildings")
```
  sheepScanRadiusBasic: 11
```
> Define the radius in which is being searched for sheeps on lv0
```
  sheepScanRadiusPerLevel: 2
```
> Increment radius by this amount per level
```
  lowestY: 40

  highestY: 100

  yRelative: 100

  highestYRelativeToFloor: true

  lowestYRelativeToFloor: true
```
> As in lumberhut
```
  townLevelRequired: true
```
> Ignore.
  
mine:
```
  basicProducingTime: 10
```
> This is the basic production time
```
  producingTimePerBlockDepth: 0.1
```
> The time, in seconds, the proucing time will raise on each block of depth
```
  depthPerBonusBlock: 7
```
> The depth requiredfor producing another bonus block
```
  efficiencyLossOnBlockGain: 0.1
```
> This defines the efficiency loss of a mine by each gained block. The lower the efficiency, the less blocks will be gained at once.
```
  useProbabilitySystem: true
```
> Mines can use a probability system, so the chance for ores raises on higher depth values
```
  gainableBlocks: DIRT, GRAVEL, STONE, COAL_ORE, IRON_ORE, GOLD_ORE, DIAMOND_ORE
```
> The blocks the mine can gain. Not used if probabilitySystem is set true.
```
  townLevelRequired: 2
```
> Ignore this, will be removed.
  ```
stock:
  timePerBlock: 0.25
```
> The time the stock will require for a item transfer is dependent on the distance of the 2nd chest. You can define the time per block distance here.
```
useDependencySystem: true
  ```
> Whether or not buildings should be dependent on each other (For later updates)
```
threadSleepTimeMilliseconds: 1000
```
> The time, im milliseconds, the plot threads will sleep. This will not affect the times defined above, But the refreshing rates of signs etc.
```
lang:
  - blablabla
```
> [You can edit the messages here]
