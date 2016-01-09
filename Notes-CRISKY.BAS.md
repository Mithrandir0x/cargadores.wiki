
This cheat program was published with an incorrect checksum value.

![The source of the cheat program](https://dl.dropboxusercontent.com/u/9123154/cdn/cargadores/risky_woods_se58.png)

At `DATA` line `200`, you see on the image that it has a checksum value of
`1113`, but the correct value is `1116`.

This can be checked by calculating the value with this little script:

```python
hex = "C7450200095F5D1FEA0000000001010143617267"
data = [ hex[i:i+2] for i in range(0, len(hex), 2) ]
sum = reduce(lambda x, y: x + y, [ int(x, 16) for x in data ])

# Expected value: FALSE
sum == 1113

# Expected value: TRUE
sum == 1116
```

I've tested this cheat program with this change, and it allows me to generate
the `COM` file, as expected.

In the game, it works nice, and gives infinite money, time and life.
