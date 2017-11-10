![The mounted lights wihout the paper shade](https://github.com/casoich/pixelmatrix/blob/master/wikipix/IMG_0712.JPG)

**Excuse the weird rotations of some of the photos. Apparently the GitHub markdown does not read the EXIF metadata of photos. Tilt your head! ;-)**

In order for the lights to have one continuous data string, I mounted them on the PVC pipe starting at the RasPi end going up, then I took the *data and clock lines only* over to the next strip to head back down. Then the data and clock lines were looped over to the third strip, and continued in that pattern. Also, at the Pi end, I tied all the +5v and the ground lines together, so that current could be distributed equally across all of the strips (at most, an LED would only be 28 pixels away from the current source. This eliminates the "brownouts" that happen on current-starved LEDs at the end of a long chain.)

My original design was 10 strips of 30 LEDS. However, in separating the 5-meter reels into 1-meter sections, I found out that the LED strips are manufactured in 1/2 meter increments and soldered together. This meant that for every spot that I wanted to separate the strip, I couldn't just cut it with scissors, I actually had to desolder the strips. I had a lot of data issues on the end LEDs after that, so I made the decision to cut the end LED off of each side of each strip.

I also originally was going to use the [Solderless DotStar and Analog RGB LED Strip Clip](https://www.adafruit.com/product/1004), and I did use them for some prototyping, but in the end it was easier for construction to just solder wire ends to the LED strip pads. (I stole the wires off the connectors though. ;-) )

The RasPi was mounted at the "bottom" end of the pipe, and a 5V, 10A power brick mounted at the top. this allows the computer to be at the most accessible end, if future hardware mods to the circuitry are needed. There is a threaded rod that spans the top of the PVC pipe (about 3/4" down from the edge) that is used for the hanger support. The pipe bears the entire weight of the light; the shade is suspended out from the tube, and not attached to the mounting at all.
  
**Test positioning for mounting the Pi. It is held in with two screws on the ethernet-side mounting holes.**
![RasPi mounted in the tube](https://github.com/casoich/pixelmatrix/blob/master/wikipix/IMG_0713.JPG)

The whole tube was surrounded by a spiral of thick armature (Aluminum) wire, and a sleeve of "poultry netting" (aka chicken wire) was formed around and tied to the armature wire, and then shaped by hand to give it a organic look. This was fastened to the PVC tube in several random spots by drilling pilot holes (roughly aligned under the armature spiral) and inserting 1 3/4" drywall screws. Short bits of craft wire tied the screw heads to the wire spiral.

This was covered in randomly-torn tracing vellum paper, in strips about 8" by 1 1/2", wet with a solution of 1 part Mod-Podge to 3 parts water. I had a fan blowing down along the length of the tube, to dry sections as I was working on it. (I had to have the lamp laying horizontal for this, since the paper was not "sticky" enough to be placed vertically.)

**Papering the mesh. The wet paper was only slightly more translucent than the final dried paper.**
![Papering the chicken wire](https://github.com/casoich/pixelmatrix/blob/master/wikipix/IMG_1607.JPG)

In retrospect, I should have clipped that straight vertical wire (that exists on both sides) because it interrupts the hex pattern of the chicken wire, and it also caused that part of the mesh to not be as shapable.