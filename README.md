# Liquid Measuring Device

Welcome! This is a project done in collaboration with Jérôme Plante. He requested a device that would allow its users to measure liquids as they are being poured into a cup. This device needs to provide feedback through audio or tactile means, as it is meant to help assist people with visual impairments.

Our team chose to create a scale. You can find out more about how it is used [here](https://wonarii.github.io/liquid-measurer-cup/).

## Table Of Contents

- [The Code](#the-code)
- [The Shell](#the-shell)

## The Code

You can find the code file on the repository. It is named "code.py". When uploading code to the microcontroller, you want to make sure to always name your active file "code.py". That's the file the QTpy will try to read first (i think...). Unfortunately, we didn't grab our libraries from the QTpy before soldering it into the scale, so you'll have to try to imagine what they look like.

I'll go through the code starting from the top to try and explain what's going on. There should be some comments left behind to guide you as well.

### imports

These are all the libraries used for the device. There was an attempt in organizing them by what they're used for, but there are some overlaps, or older libaries we ended up not needing.

### variables

Most of the variables used in the code are all at the top and organized into categories based on what they're used for.

You'll notice lots of "note" variables. Those are for the beeps. The notes range from 0-127 but we tried to stay around the 80 range, since 80 was Jérôme's preferred pitch.

Something to note with circuit python is that the global variables declared at the top cannot be affected from within functions unless it is specified in the function that we want to use the global variable, and not a new local one with the same name. That's why some functions have returns to change variable values. You can learn more about circuit python scope [here](https://learn.adafruit.com/arduino-to-circuitpython/variables-types-scope#scope-3005750)

## The Shell

### The Guide

### 3D Printing

## The Buttons and Wiring

## The Audio

### Beeps

### Voicelines

## Known Issues and Potential Solutions

## Resources
