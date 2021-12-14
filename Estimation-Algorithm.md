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

The preprocessing of the sensor data before inserting the measured height above ground level and acceleration in z direction into the kalman filter is done in the following way. It is important to note here that the preprocessing is done in an individual task and that the following illustration is done in this task.

![](https://github.com/catsystems/cats-docs/blob/main/concepts/v2/preprocess.svg)

1. Get Raw Sensor Values: Save the raw sensor values from the global variable (written by the sensor read task) locally in the preprocessing task.
2. Eliminate faulty Sensors: By doing sanity checks (out of bounds, freezing) on the sensors, faulty ones should be discarded. Sensors can be disabled but also reenabled if the sensor elimination decides so.
3. Average Sensors and Convert to SI units: To reduce computational burden the sensor values are averaged already here by using the sensor elimination data. Only non-eliminated sensors are averaged. Then the raw sensor values are converted to SI units.
4. Calibrate z direction: This unit is only called when a FSM transmission from MOVING to READY is detected. This unit computes the "up" direction by comparing the current linear acceleration measurement to gravity. Its output is an angle and axis which now define the z direction of the rocket.
5. Transform Data: By using the calibration data the linear acceleration is transformed to the correct coordinate frame. Also, the measured pressure is transformed to the correct height by using the barometric formula.
6. Median Filter Data: The measured height and linear acceleration in z direction are now median filtered with a filter length of 9 to reduce spikes in measurements.

The linear acceleration and measured height are then written into a global variable where the state estimation task can grab them to compute height and velocity.


## State Estimation

The state estimation task is responsible to compute velocity and height which are needed by the fsm task to compute the current flight phase. For this a simple linear kalman filter is implemented. We assume the following equations for the prediction step:

![](https://github.com/catsystems/cats-docs/blob/main/concepts/v2/kf_prediction.PNG)

and the following equation for the update step:

![](https://github.com/catsystems/cats-docs/blob/main/concepts/v2/kf_update.PNG)

By then discretizing the equations and using the standard linear kalman filter equations we get the corresponding filter. 

The output of the kalman filter are then written back into global variables for the FSM task to use.


