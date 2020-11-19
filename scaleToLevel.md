Basically how this works is that, by default a profile that has a strictness setting:

```
strictness = 50
````

Will always be considered at that strictness. However, you can have a filter get more strict as your character levels by using scaleToLevel. This works in two different ways.

The first way:

```
strictness = 50
scaleToLevel = true
```

In this way your strictness will scale linearly up to what you have set it to, as your character levels. So, say you are level 30 (half way to the max of 60), then your strictness will be 25 (half way to what your strictness setting is). It will continue to scale until you hit max level, where it will finally reach the strictness declared in profile. The formula for determining current strictness is such:

```
= strictness * level / 60
```

The second way:

```
strictness = 50
scaleToLevel = "slow"
```

In this way it starts by scaling slowly, then eventually it gets faster until it reaches the same conclusion in the first way (where strictness reaches its peak when you hit max level). The formula for determining current strictness is such:

```
= strictness * level / (120 - level)
```