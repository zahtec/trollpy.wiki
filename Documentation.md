## Overview

There is one thing I would like to point out before the documentation begins:

- Functions have the save parameters as their builtin version, this is to mimic them so if the user has an IDE that shows functions parameters while they enter them they will not become suspicious. However, most of these parameters are ignored as the point is the function does not do its original action quite the same way.

Make sure to import Trollpy using the keyword `builtin` and also make sure it is last on the imports so that it overrides any previous imports.

Happy trolling! :trollface:

## Functions

Functions are currently the only items that Trollpy has, although entire classes may be introduced in the future

### Enumerate

**Original Behavior:** Iterates over an iterable object and generates (yields) a tuple including firstly the index of the item within that object, and then the item itself.

```py
for i, item in enumerate(['Hello', 'World', 'Troll']):
    print(i, item) # 0 Hello, 1 World, 2 Troll
```

**Trollage Behavior:** Iterates over an iterable object and generates (yields) a tuple including firstly a random integer from 0 - (length of iterable-1), and then the item itself.

```py
from builtin import enumerate

for i, item in enumerate(['Hello', 'World', 'Troll']):
    print(i, item) # 2 Hello, 0 World, 0 Troll
```
*Note: The indexes in this provided example are random, they wont be exactly like this for you*

Congrats, you've reached the end of the document! If you want to contribute to this repository, please read the [Contribution Guide](https://github.com/zahtec/trollpy#-contribution-guide)