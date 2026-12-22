# Servo library


This library allows an Arduino board to control RC (hobby) servo motors. Servos have integrated gears and a shaft that can be precisely controlled. Standard servos allow the shaft to be positioned at various angles, usually between 0 and 180 degrees. Continuous rotation servos allow the rotation of the shaft to be set to various speeds.

The Servo library supports up to 12 motors on most Arduino boards and 48 on the Arduino Mega. On boards other than the Mega, use of the library disables `analogWrite()` (PWM) functionality on pins 9 and 10, whether or not there is a Servo on those pins. On the Mega, up to 12 servos can be used without interfering with PWM functionality; use of 12 to 23 motors will disable PWM on pins 11 and 12.

To use this library:

```
#include <Servo.h>
```

## Timers

The library uses 16-bit hardware timers to generate the servo pulses. Each timer controls up to 12 servos. Another library that uses the same timer may not compile or work together with this library.

On boards of the "Arduino AVR Boards" platform, the timers are used in this order:

| Board | Timers |
| --- | --- |
| UNO, Nano, Pro Mini (ATmega328P, ATmega168) | Timer1 |
| Leonardo, Micro (ATmega32U4) | Timer1 |
| Mega, Mega 2560 (ATmega1280, ATmega2560) | Timer5, Timer1, Timer3, Timer4 |

The first 12 `Servo` objects in a sketch use the first timer in the list, the next 12 use the second timer, and so on. The timers for each architecture are defined in the `ServoTimers.h` file in the matching folder under [`src`](https://github.com/arduino-libraries/Servo/tree/master/src).

## Circuit

Servo motors have three wires: power, ground, and signal. The power wire is typically red, and should be connected to the 5V pin on the Arduino board. The ground wire is typically black or brown and should be connected to a ground pin on the Arduino board. The signal pin is typically yellow, orange or white and should be connected to a digital pin on the Arduino board. Note that servos draw considerable power, so if you need to drive more than one or two, you'll probably need to power them from a separate supply (i.e. not the 5V pin on your Arduino). Be sure to connect the grounds of the Arduino and external power supply together.

## Examples

* [Knob](https://www.arduino.cc/en/Tutorial/Knob): control the shaft of a servo motor by turning a potentiometer
* [Sweep](https://www.arduino.cc/en/Tutorial/LibraryExamples/Sweep): sweeps the shaft of a servo motor back and forth
