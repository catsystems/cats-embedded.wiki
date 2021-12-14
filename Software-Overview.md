# Software

The CATS software is based on freeRTOS. Every Task is running with 100 Hz.

## High-Level Overview

The tasks as well as Inputs and Outputs are shown in the following image.

![](https://github.com/catsystems/cats-docs/blob/main/concepts/v2/task_overview.svg)

In the following, the tasks are quickly explained at a high level. For more information, refer to the corresponding wiki entries on the right.

**Init:**

The Init task is the first task which is created at startup. It initializes all hardware interfaces and all other tasks. Once it is done initializing everything it only checks for USB inputs to open the USB communicator task if needed.

**Sensor Read:**

This task just reads out the sensors which are on the current board.

**Health Monitor:**

This task reads out battery voltage and checks if pyros are connected. If any errors are thrown in other tasks, it catches those errors and buzzes the error code.

**Preprocessing:**

This task takes the raw sensor data and preprocesses it to be injected into the state estimation task. 

**State Estimation:**

This task computes the current height and velocity of the rocket using the data provided by the preprocessing task.

**FSM:**

This task computes the current flight phase based on preprocessing and state estimation data. Some values of the FSM task can be changed by the user.

**Peripherals:**

This task takes the events thrown by the fsm and checks if actions have been mapped to events by the user. Those actions are saved in the settings. If any actions have been mapped, the peripheral task throws them.

**Settings:**

This is not a task but a memory region. The USB communicator reads and writes into that memory region.

**USB Communicator:**

This task is the interface between the user computer and the CATS flight computer. Only once a command per USB was recognized is this task opened. Otherwise it is not active.

**Recorder:**

 This task is connected to every other task by a recorder queue. If a task needs to record something on the flash chip it inserts the data into the queue and the recorder task empties this queue by recording the data onto the flash chip.