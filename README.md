# IoT Smart Parking Barrier

An automated parking barrier built on a Raspberry Pi. It counts the cars that enter and leave the parking lot, and a website lets you open or close the barrier remotely.

## Features

- **Entry counter:** counts every car that comes in.
- **Exit counter:** counts every car that goes out.
- **Live availability:** the number of cars inside is updated in real time (+1 on entry, −1 on exit).
- **Remote control website:** open or close the barrier from a web page.
- **Automatic barrier:** a servo motor lifts and lowers the barrier.

## How it works

```
[Entry sensor] ──┐
                 ├──► [Raspberry Pi – Python] ──► [Servo motor = barrier]
[Exit sensor]  ──┘            │
                              ▼
                     [Web app – Flask / Django]
                     • Cars in / cars out
                     • Open / Close buttons
```

## Hardware

- Raspberry Pi
- 2 ultrasonic sensors to detect cars at the entry and at the exit
- Servo motor (barrier)
- Breadboard and jumper wires

## Software

- Python (sensor reading, counters, motor control, multithreading with locks)
- Flask / Django (web interface)

## My role

I designed and built the whole project myself: the wiring, the sensor code, the entry and exit counters, the servo motor control and the website to open and close the barrier.

## Context

School project – Computer Engineering Technology, Collège La Cité.
