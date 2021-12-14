# Introduction

The CATS flight computer is capable of estimating the velocity and height of the rocket at high precision. This is due to a combination of data preprocessing, sensor elimination, sensor calibration and Kalman filtering. The brain of the estimation algorithm is the finite state machine which uses the data provided by the sensors and kalman filter to make decisions about what stage the flight computer or rocket is in. In the following chapters the preprocessing, sensor elimination, calibration, kalman filtering as well as the FSM are explained.

## Finite State Machine

The FSM takes as an input the values provided by the preprocessing task as well as the velocity and height given by the state estimation task. Its sole purpose is to define the current flight phase. By doing so, the correct events can be thrown. The FSM for the CATS flight computer is set up in the following way:

![](https://github.com/catsystems/cats-docs/blob/main/concepts/v2/fsm_excalidraw.svg)

The black lines show possible transmissions. The conditions for said transmissions are the following:

1. Very low gyrometer and acceleration action over a span of 10 seconds
2. A change of angle of more than 20° regarding the calibrated z direction (up)
3. An acceleration of more than X (user defined) g's over 100 ms.
4. Measured acceleration is smaller than 0 m/s^2 over 300 ms.
5. Computed velocity is smaller than 0 m/s over 300 ms.
6. Computed velocity is smaller than -30 m/s over 500 ms.
7. Computed height is smaller than  Y (user defined) m over 500 ms.
8. Computed velocity is in a band of +- 2 m/s around 0 for over 2000 ms.

At each transission the corresponding event is thrown. The event can be freely configured to do whatever the user wants do to. The events and actions are explained in more details in the corresponding wiki entry.

## Preprocessing

![](https://github.com/catsystems/cats-docs/blob/main/concepts/v2/preprocess.svg)


