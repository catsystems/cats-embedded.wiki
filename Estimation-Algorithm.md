# Introduction

The CATS flight computer is capable of estimating the velocity and height of the rocket at high precision. This is due to a combination of data preprocessing, sensor elimination, sensor calibration and Kalman filtering. The brain of the estimation algorithm is the finite state machine which uses the data provided by the sensors and kalman filter to make decisions about what stage the flight computer or rocket is in. In the following chapters the preprocessing, sensor elimination, calibration, kalman filtering as well as the FSM are explained.

## Finite State Machine