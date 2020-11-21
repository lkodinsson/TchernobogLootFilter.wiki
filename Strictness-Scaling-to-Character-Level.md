Basically a profile that has a strictness setting:

```
strictness = 50
````

Is normally simply considered to be at that strictness. However, you can have the filter start at a lower strictness and scale up to that value as your character levels by using scaleToLevel. This works in two different ways.

The first way:

```
strictness = 50
scaleToLevel = true
```

In this way, your strictness will scale linearly as your character levels. So, say you are level 30 (half way to the max of 60), then your strictness will be 25 (half way to what your strictness setting is). It will continue to scale until you hit max level, where it will finally reach the declared strictness. The formula for determining current strictness is:

```
current strictness = strictness * level / 60
```

The second way:

```
strictness = 50
scaleToLevel = "slow"
```

In this way, your strictness will start by scaling slowly, then eventually it gets faster until it reaches the declared strictness as you hit maximum level. The formula for determining current strictness is:

```
current strictness = strictness * level / (120 - level)
```