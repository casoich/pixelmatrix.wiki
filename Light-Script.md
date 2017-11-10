### _clearly, these pages aren't edited yet..._



### _Notes_
1. I believe I found there is a memory leak in the `Adafruit_DotStar_Pi` library that causes a memory leak every time there is a call to the`.color()` method in their `dotstar.c`library. I've documented it on their library page [here.](https://github.com/adafruit/Adafruit_DotStar_Pi/issues/15) This includes a Python method that performs the same function, but does not leak.