Welcome to the Kernkraft wiki!

This will be a documentation of the Kernkraft & Kernschmelze plugin suite.

1. 1 [Kernkraft](#kernkraft)
1. 2 Features
1. 3 Supported Scripts
1. 4 Filters
1. 5 User Interface
2. 1 [Kernschmalze](#kernschmelze)


## Kernkraft
»Kernkraft« is a tool that might help you to be easily confronted with all the neccessary pairs your Font provides (no matter how extended the character set is). If you want to kern the glyph `k`, without any filtering checkboxes but `Skip Components` checked, you will get a tab with a bunch of stings like:
```
__Letter:
HHOHAknnoi
HHOHÆknnoi
HHOHBknnoi
HHOHCknnoi
HHOHDknnoi
...
HHOHkaknnoi
HHOHkæknnoi
HHOHkbknnoi
HHOHkcknnoi
HHOHkdknnoi
...
__Punctuation:
HHOHk*knnoi
HHOHk\knnoi
HHOHk·knnoi
HHOHk•knnoi
HHOHk:knnoi
HHOHk,knnoi
HHOHk…knnoi
HHOHk!knnoi
HHOHk¡knnoi
HHOHk#knnoi
...
__Symbol:
HHOHk¢knnoi
HHOHk$knnoi
HHOHk€knnoi
HHOHk£knnoi
HHOHk¥knnoi
...
```
And so on. The presentation of kerning strings depends on the Font’s character set. No predefined lists are used, as they would cause the overlooking of glyph pairs.

Navigate through your glyphset with your keyboard: ←,  → and hit enter ⏎ to open the new tab(s).

Putting the caret to the right hand side of the to-be-kerned-glyph (in this example `k` --> `HHOHk|aknnoi`) allows you to kern both sides (`ka` and `ak`) with the Glyphs kerning shortcuts `ctrl + opt + ←/→` for left and `cmd + opt + ←/→` for right . Hold `shift` for 10 units increments.Then just use the up or down keys to dedicate yourself to the next kerning pair.

The checkboxes help you to increase the speed of your workflow. In the very beginning it could be useful to have `Skip already kerned pairs` unchecked. `Skip Components` and `Skip Kerning Group Members`could be checked in most cases. This means, that you are not confronted with duplicates of an already kerned pair (e.g. KA, KÄ, …). In case you want to see them anyway, uncheck these boxes.

The other settings are hopefully self explanatory. Let me know if you got any questions.

## Kernschmelze
»Kernschmelze« is a tool that will help you interpolate the kerning (given a glyphs file with at least 2 masters). It uses the weight value to calculate, no further axes (e.g. width) are currently supported.