*Mt. Brighton Avalanche Oscillator* is a community-developed and open-source kit designed specifically for learning. Its low part count, low complexity, and low cost is coupled with a transparency in design and function that makes it easier to understand and describe what is happening with the electricity and sound. When complete, you'll have a simple, standalone battery operated synthesizer with a single knob for changing the pitch of the sound that you can plug headphones into, or other music gear.  

Assembly requires basic soldering skills and tools, and should take 20-30 minutes to complete on average. If you are new to soldering, or it's been a while, take a look at the [Adafruit Guide To Excellent Soldering](https://learn.adafruit.com/adafruit-guide-excellent-soldering) as well before picking up that iron!  

![diagonal cutters, soldering iron, Phillips screwdriver and solder](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/IMG_4376.jpg)

---

### 0. Prep

Before you begin, take a moment to inspect the contents of your kit and ensure that all parts are present and accounted for. It may help to review the instructions from start to end before you begin - perhaps while your soldering iron is warming up! :sweat_smile:  

![kit contents](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/IMG_4359.jpg)

### 1. Resistors

The kit includes two resistors, whose characteristics are indicated by colored bands along their length. If you'd like to learn how to "read" a resistor, [Adafruit has a great resource for this](https://learn.adafruit.com/adafruit-arduino-lesson-2-leds/resistors) - otherwise, just trust us that *orange-orange-brown-gold* means `330` Ohms (with 5% tolerance) and *red-red-orange-gold* means `22k` (`22,000`) Ohms. :rainbow:  

![resistors](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/IMG_4368.jpg)

Place each resistor as indicated (`330` and `22k` on the silkscreen respectively) by bending their legs at right angles from the component and pushing them through the [through-hole vias](https://en.wikipedia.org/wiki/Via_(electronics)#In_PCB) on the PCB. Resistors do not have polarity, so you can put them either way round.  

![resistor legs - bent](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/IMG_4377.jpg)

![resistor placement](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/IMG_4378.jpg)

Angle the legs so that the components are held in place by the resulting tension, and solder the legs in place by heating both leg and pad (the shiny ring around the through-hole via) with your soldering iron and feeding it solder to create a joint. An ideal joint will be shiny and smooth with a slightly concave surface. If you are happy with your joint, trim the legs with diagonal cutters to keep things tidy and prevent short-circuits. If your joint appears dull or has too much or too little solder, don't worry - you can re-work it, just be careful not to heat the components or board excessively with your attempts. :hotsprings:  

![resistor legs - snipped](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/IMG_4379.jpg)

### 2. LED

Unlike the resistors, LEDs do have [polarity](https://learn.sparkfun.com/tutorials/polarity/all). Usually, the longer leg on an LED indicates the *anode*, or positive pin; also, LEDs typically have a "flat" side, indicating the *cathode*, or negative pin. If you're not certain, you can always use the diode setting on your multimeter to double-check.  As with the resistor, push the legs through the through-holes corresponding to the LED on the silkscreen (two concentric circles). Again, be sure that the long leg is through the `+` hole and the flat side is opposite it. :rotating_light:  

![LED legs](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/IMG_4381.jpg)

Before soldering, double-check that the LED is sitting flush against the board:  

![LED flush placement](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/IMG_4382.jpg)

Now angle out the legs, solder, and snip, as with the resistors.  

### 3. Transistor

The most complicated component used in this project is the [transistor](https://learn.adafruit.com/transistors-101). The transistor is what creates the oscillation in our circuit, and the oscillation is what creates the sound! We're going to remove the middle (base) pin from our transistor with the diagonal cutters as shown:  

![transistor base pin removal](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/IMG_4384.jpg)

and then push the two remaining outer legs through our PCB as indicated by `2N3904` on the silkscreen, with the flat side toward the bottom.  

![2N3904 placement](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/IMG_4386.jpg)

Bend, solder, snip, and move on!  

### 4. Capacitor

While some capacitors do not have polarity, the `2.2uF` [electrolytic capacitor](http://www.capacitorguide.com/electrolytic-capacitor/) used by this kit does, and it is indicated by the large `-` symbols aligned with the negative leg on the component's case. Find `2.2uF` on the silkscreen, ensure the `-` leg goes through the hole *opposite* the `+`, ensure it's fairly flush to the PCB, then bend, solder snip!  

![capacitor placement](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/IMG_4388.jpg)

### 5. Audio Jack

In order to get sound out of our circuit, it features a `3.5mm` mono jack, similar to what you may have used with wired headphones. Orient the 3 pins as indicated on the silkscreen and solder and trim as needed. :headphones:  

![mono jack placement](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/IMG_4391.jpg)

### 6. Potentiometer

The trimmer potentiometer (or "knob"!) adds interactivity to the circuit by allowing resistance to be varied by the performer. Because of the force that may be exerted on the small pot, it has two, much heavier legs than you've encountered so far, in addition to the three active pins (ends and wiper). These may take a little more solder than you're used to, but be sure to fill the larger through-hole via and create nice joints so that your pot is secure. :potable_water:  

![potentiometer placement](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/IMG_4392.jpg)

![potentiometer soldered](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/IMG_4393.jpg)

### 7. Battery

At this point, your circuit is almost complete - except it lacks power! In order to not have to deal with voltage conversion, we're using an `A23` battery, and the associated holder, to provide the juice we need. The battery holder comes with a screw and nut, which allow it to be affixed to the PCB (just finger tight should be fine).  Note that in order for the holder to lay flat against the PCB, the wires should sit within the indentations on either side of the holder. :battery:  

![battery holder](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/IMG_4395.jpg)

![battery holder indentation](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/battery_indentation.jpg)

![battery holder affixed](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/IMG_4397.jpg)

Trim the positive (red) and negative (black) wires to an appropriate length in order to comfortably reach the `RED` and `BLACK` vias on the PCB. Strip about `1/4"` of the insulation from the wire with wire strippers, your diagonal cutters, or if you have good dental insurance, your teeth! Solder and trim, this time from the back.  

![battery holder soldered](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/IMG_4402.jpg)

![finished front](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/IMG_4403.jpg)

### 8. Finishing touches

Review your board to ensure all solder joints are good, nothing is short-circuiting, and all of the components are placed as indicated. Next, celebrate your success by writing your name on the white portion of the PCB! :name_badge:  

![built buy](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/IMG_4404.jpg)

Now, add the battery, with the negative side pushing against the spring. :zap:  

![battery insertion](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/IMG_4405.jpg)

There's no on/off switch, so as soon as the battery completes the circuit, we're live! The LED should be lit, and nothing should be smoking - if either of these are not true, remove the battery immediately and seek troubleshooting assistance. Plug a portable speaker into the mono jack, set an appropriate volume level, and tweak the potentiometer knob until your heart's content! Congratulations! You just created an electronic instrument!! :metal: :bowtie: :metal:  

![LED lit](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/raw/master/media/720/IMG_4406.jpg)

If it isn't working as expected, take a look at our [troubleshooting guide](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/wiki/Troubleshooting) for some ideas on where to look for issues. 
