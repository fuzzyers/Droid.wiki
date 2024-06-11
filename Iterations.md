# Iterations

Here I will detail my goals with each successive iteration as well as what I ended up with how it worked and what it will need going forward

## ~~Iteration 1~~
The first build will be an upgraded Redbot running basic computer vision on a Raspberry Pi

This will be good for giving me a baseline on the capabilities of the raspberry pi when trying to control a small robot and calculating with computer vision to avoid obstacles at once

## Iteration 2
We will be going into using an astromech model that will be printed.

- Head will turn with the use of a servo motor
- will have brushless motors powering its feet

I have decided to use small Dc Motors due to the lightweight nature of the robot it also means they are cheaper and put less concern on me using higher grade materials or complex designs for 3D printing to mount them on.

I have chosen to use an Arduino Motor Shield Rev3 because it supports the addition of 2 Motors as well as being mounted onto a shield allows it to keep the wiring tidy. However, I will still need at least one more Control Board for the Arduino Servo Motor.

### Arduino Motor Shield rev3
Pros
- Availability is Good
- Official Arduino Product
- Well Documented
- Also newer

Cons
- It is a bit more expensive than other products

Issues Related to Implementation

- I have had a setback when testing the components I started off by soldering jumper cables to the motors.
- I then tested them by connecting them up to some power and seeing if they spin.
- After Assuring that they worked I connected them up to the arduino motor shield running the demo code arduino supplies for testing. This is where I ran into an issue with dulling out a low buzz but not turning I then went through testing different power supply with the arduino as well as checking the voltage that was being received.
Which I then found the output was minimal. After some more testing of the system, I was ready to rule it as a manufacturing error, when taking a look at the code once more I ended up finding out that the issue was arduinos supplied code specifically a variable which was set way too low and was not listed as something that may need altered.
```
//set work duty for the motor
analogWrite(pwmPin, 30);

```

When writing to the motor it was giving the value 30 which from my estimation was affecting the power draw to be too low which I then set too a 100 which got it working.