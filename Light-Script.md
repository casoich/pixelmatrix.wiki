![counter display](https://github.com/casoich/pixelmatrix/blob/master/wikipix/Iteration%20counter.png)
The script that actually runs the lights is in Python, and is loosely based off of this project: [DotStar Pi Painter](https://learn.adafruit.com/dotstar-pi-painter/). it includes a sub-project, the [Adafruit GPIO Halt](https://github.com/adafruit/Adafruit-GPIO-Halt) utility, that allows for a clean shutdown of the Raspberry Pi via a hardware button push.

The light scheme I'm using for this project is a rectangular matrix of pixels (**PixelMatrix**, get it?) in a 28x10 configuration. I use various methods for drawing to the matrix, depending on the light show. I can calculate the serial position of the light from *x,y* coordinates with the following routine (which takes into account zig-zag nature of the light positions):

    def coordToLight (x,y):
	    lightPos = y*pixelrow
	    if(y%2==1):
		lightPos+=x
	    else:
		lightPos+=(pixelrow-x-1)
	    return lightPos

For some of the routines, I also use a python bitmap object to be able to do things like draw text to the matrix (helpful to do things like scroll the IP, or display the frame count.) Most of the routines in the [pixelmatrix.py](https://github.com/casoich/pixelmatrix/blob/master/Adafruit_DotStar_Pi/pixelmatrix.py) script are self-explanatory.

***
### _Notes_
1. I believe I found a memory leak in the `Adafruit_DotStar_Pi` library that causes a memory leak every time there is a call to the`.color()` method in their `dotstar.c`library. I've documented it on their [library page](https://github.com/adafruit/Adafruit_DotStar_Pi/issues/15) . It will eventually consume all available memory on the Pi and crash the process (not good for a project that's supposed to be a light sculpture). 
My script includes a Python method that performs the same function, but does not leak. _Update 15Nov17: I submitted a pull request to Adafruit to fix this memory leak, and they merged it in._
2. I am using Python 2.7.x and _not_ 3.0.x. This is what the library originally used, and I think that trying to use this script with Python 3.0.x will probably break some stuff.