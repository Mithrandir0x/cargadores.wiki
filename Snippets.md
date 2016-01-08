
## Validate `DATA` statements

This python function verifies hexadecimal strings by checksum.

```python
"""
:param hex: A string of hexadecimal values
:param checksum: The sum of all unsigned integer represented hex values
"""
def validate(hex, checksum):
	data = [ hex[i:i+2] for i in range(0, len(hex), 2) ]
	sum = reduce(lambda x, y: x + y, [ int(x, 16) for x in data ])
	print sum == checksum
	print sum
```
