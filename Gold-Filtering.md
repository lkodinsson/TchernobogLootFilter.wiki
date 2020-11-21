Since it is tedious to pick up many small piles of gold, it may be better worth your time to filter out small piles. You can decide what amount is the smallest size is you are willing to pick up, and the filter will hide the rest. For example, if you decided you didn't want to see anything smaller than 5000 gold:

```
goldLimit = 5000
```

If you wanted the filter to filter gold based on your character level you will need to configure how strict you want the filter to be on gold. This requires using the goldStrict variable. If you were to use the value set in the default profile:

```
goldStrict = 30
```

It will scale based on your level like so:

```
goldLimit = 3 * (playerLevel ^ 2) / 5
```

Effectively no gold is filtered at level 1, and at level 60, gold piles smaller than 2160 will be filtered out.

Increasing goldStrict will increase the multiplier, and increasing strictness will decrease the divisor.

The actual formula is:

```
goldLimit = ((goldStrict / 10) * playerLevel ^ 2) / (5 - strictness / 100 * 4)
```
