![protoshield circuitry](https://github.com/casoich/pixelmatrix/blob/master/wikipix/IMG_0653.JPG)

I don't have a schematic for the circuit, because frankly I just laid the components on the protoshield directly from the plans in my head. It's basically a [74AHCT125 - Quad Level-Shifter (3V to 5V)](https://www.adafruit.com/product/1787) chip to convert the 3v RasPi logic up to the 5v that the [Adafruit DotStar Digital LED Strip - White 30 LED](https://www.adafruit.com/product/2238) requires. I had two channels going on the chip, one for `data` and one for `clk`. These were tied to the SPI pins on the RasPi, but I believe that you can use ANY two GPIO pins.

![Full board](https://github.com/casoich/pixelmatrix/blob/master/wikipix/IMG_0217.JPG)
As is typical of my light projects, I actually brought the regulated 5v supply onto the shield board, and powered the RasPi from the `+5` and `gnd` pins. This way, all of the current that's passing into the lights won't get routed through the RasPi's onboard regulator (It also means that I have to make _sure_ that the power supply is 5v!) I also had a 1000µF capacitor across the power leads, to buffer out power-up spikes, which could fry the lights.

The power supply is a [5V 10A switching power supply](https://www.adafruit.com/product/658), which is actually NOT sufficient to run all the LEDs at full white brightness, but with the light shows I had planned, it was enough.

Note that in the picture, the two utility buttons are connected to pins #21 and #20. It turned out that pin #20 was reserved for some other function, so I had to move that switch to pin #6. The switch closest to the ethernet was the "change show" utility switch, and the other was patched into the `Adafruit-GPIO_Halt` lib, to do a clean shutdown of the Pi. (I also never use it. ;-) )

When I built this project, the Raspberry Pi 3 was out, but the [Raspberry Pi Zero W](https://www.adafruit.com/product/3400) was not. I don't really see any reason why this project couldn't be built with the smaller RasPi. For my purposes, I require a WiFi connection to be able to control the light.

Here is the [parts list](http://www.adafruit.com/wishlists/449195) for the electronics. Most of the other stuff is from various hardware stores.