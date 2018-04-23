# Colors
Standard color format is normal RGB `(RR, GG, BB)`. BlockEngine come with library `color` that's may help you.
### Features 
- FromHex - function that's take color hex code and convert to RGB.
  - arguments format `#RRGGBB` or `RRGGBB`
  - returns `(RR, GG, BB)` or throws ValueError 'Ivalid hex color code'
- List of 746 common colors
### Example usage 
```Python
from blockengine import color
myColor = color.Blue_Bell  #(162, 162, 208)
HexColor = color.FromHex("#FF12AF")  #(255, 18, 175)
```
with alias
```Python
from blockengine import color as c
myColor = c.Blue
HexColor = c.FromHex("#FF12AF")
```
"I'm lazy"
```Python
from blockengine.color import *
myColor = Blue
HexColor = FromHex("#FF12AF")
```

Full color list in plain text you can found here https://gist.github.com/YuxiUx/0d804e12363a1b9d55e40ab08e0f3531 or if you using IDE, autocomplete can help too.
