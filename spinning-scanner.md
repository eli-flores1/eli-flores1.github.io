# Unit 2: Simple Spinning Scanner

In this unit, our class started working toward a big goal: building our own **3D scanner**. Before we can scan something in 3D, we have to start simple. This first step was a **2D spinning scanner** that turns in a circle and measures the distance to things around it, sort of like a lighthouse that "sees" with sound instead of light.

## The Big Plan

The full project is a 3D scanner, and we're building it in steps:

1. **Spinning 2D scanner** (this entry): spin a distance sensor in a circle to map what's around it
2. **Add a second motor** so the scanner can move up and down too
3. **Combine them** to scan an object in 3D

## What I Built

My scanner uses:

- **Elegoo Uno R3** (an Arduino board)
- **Stepper motor**: a motor that turns in tiny, exact steps instead of just spinning freely
- **A4988 stepper driver**: a small board that sits between the Arduino and the motor and gives the motor the power it needs
- **Ultrasonic distance sensor** mounted on the motor so it spins around and takes distance readings

![My spinning scanner](/images/spinning-scanner.jpg)
*My scanner setup with the stepper motor and distance sensor.*

## How It Works

The motor turns the sensor a little bit at a time. At each step, the sensor measures how far away the nearest object is. After a full spin, you have a ring of distance measurements that shows the shape of what's around it.

I'm still new to coding, so **I used AI to help write the code** for controlling the motor and reading the sensor. I tested it, saw what went wrong, and asked for fixes until it worked.

## Where I'm At

The biggest step so far was getting the **stepper motor working with the A4988 driver**. The wiring was tricky, and the motor didn't move right at first. After fixing the connections, I got the motor turning in controlled steps.

## Challenges

- Wiring the A4988 driver correctly took a few tries
- The motor needs its own power, not just the Arduino's
- Keeping the sensor steady on top of the spinning motor

## Next Steps

Next, I'm adding a **second stepper motor** so two motors can run at the same time. That's what will let the scanner move in more than one direction, which is the key to eventually scanning in 3D.
