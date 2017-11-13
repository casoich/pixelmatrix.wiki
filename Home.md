# PixelMatrix


### The **PixelMatrix** project, a LED-lamp light sculpture that uses a Raspberry Pi 3 to drive 280 LEDs, along with a NodeJS server to serve Angular-based control pages to the local subnet. 
![PixelMatrix running](https://github.com/casoich/pixelmatrix/blob/master/wikipix/IMG_1676c.jpg)

## [Circuitry](https://github.com/casoich/pixelmatrix/wiki/Circuitry)
The basis for this project is a Raspberry Pi 3, driving 10 meter* long strips of DotStar individually-addressable LEDs.
_* 28 out of 30 lights in the meter, explained in the Construction section._

## [Construction](https://github.com/casoich/pixelmatrix/wiki/Construction)
The lights were mounted longitudinally along a PVC pipe in 10 rows equally spaced around the pipe. The diameter of the pipe was picked so that, with 10 rows, the inter-strip spacing was fairly close to the pixel pitch of the strips (in this case, 30 per meter).

## [Light Script](https://github.com/casoich/pixelmatrix/wiki/Light-Script)
The lights are driven by a Python script that has several pre-built show algorithms, that can be controlled and switched via local hardware buttons, command-line parameters (used for dev only), and via TCP messaging from the local NodeJS server.

## [Server](https://github.com/casoich/pixelmatrix/wiki/Server)
The NodeJS server is a heavily-modified Express scaffold (originally used for an aquaponics app) to serve up control pages, and provide parameters to the Python script via polling.