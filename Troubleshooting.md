Uh oh. Sometimes a build doesn't go quite right. Don't worry, it happens even to well seasoned builders. Here are a few tips for troubleshooting. 

# Make sure you have the right state of mind

Before troubleshooting make sure you're not stressed out, tired, hungry, or upset. Let's face it, we're human and it can be pretty disappointing to get to the end of a build and it doesn't work. Many long-time builders can tell you horror stories about how they pushed through and tried to fix something when they weren't in the right state of mind, only to make things worse. Sometimes taking a break is the best first troubleshooting step you can do. 

# Check the parts

Do you see any parts that look damaged? Missing? Double-check that the parts were put in the correct way around (especially for LED, diode, battery, and transistor). 

# How's the soldering?

Look for any cold solders. Or any places you might have missed soldering. "Re-flow" the solder joints. This means reheating the joints and tapping in just a tiny bit more solder to re-do the joints one more time. Sometimes a solder joint will look ok, but it isn't. 

# Time to test!
Time to break out the multimeter. We'll measure a few places and see if we can narrow down the location where something went wrong. It might be that a part looked fine but is broken or misbehaving. Generally, you want to follow the circuit diagram and step-by-step to see if you can find a spot that measures bad. Then, you can probably narrow things down to that spot, where it first measured bad. 

## Check the battery
Let's start with the power source. Have the battery in the synth, and twist the knob in the lower left fully to the right (clockwise) position. Put your multimeter into DCV mode (so it's reading in the tens - mine says "20" for that setting) and then place the red probe on the + and the black probe on the - like shown in the picture below. It should read somewhere around 12 volts. If it reads zero, or close to it, then maybe your battery is dead. If you get a negative number then you might check the battery or battery holder/wires aren't in backwards. 

![BB2FF19E-045C-411A-8A5D-6B652B84EF22_1_201_a](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/assets/6989685/b1136949-6ee8-425e-aef1-7f39978c97a1)

## Check the first resistor
Take the battery out of the synth and set the multimeter to the resistance/ohms setting like you see in the picture. Then place the red probe at the top and the black probe on the bottom, like in the picture below. You should get a reading somewhere around 330 ohms. If you get a number that's really off, test that the 22k ohm resistor didn't accidentally get placed where the 330 ohm resistor should be. (see the picture for "check the second resistor" for that setting and reading)
![1F39AD2D-9B51-411F-99A8-213A219139FF_1_201_a](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/assets/6989685/ce735dda-1de9-4f0f-9ec4-4f9586806880)

## Check the potentiometer
With the battery in, and knob to the full clockwise position, set the multimeter back to DCV and place the red probe on the + and the black probe on the top-right-most pin of the potentiometer. You should see a reading somewhere around 2 volts. If you were to twist the knob fully counter-clockwise, it should change to 0. If you're getting readings that are really off - like always 0 - then there might be something wrong with the potentiometer. Replacing it might be required. 
![C0551B63-D9FC-4DC1-BB69-D117F77267E4_1_201_a](https://github.com/NorthCoastModularCollective/Mt.-Brighton-Avalanche-Oscillator/assets/6989685/23c13cab-0669-4653-8282-14076b851db6)

## Check the transistor

7.9

## Check the capacitor

9.6

## Check the LED

1.6
