# Software

The CATS software is based on freeRTOS. Every Task is running with 100 Hz.

## High-Level Overview

The tasks as well as Inputs and Outputs are shown in the following image.

%% FSM Task
The FSM task takes as an input the values provided by the preprocessing task as well as the velocity and height given by the FSM task. Its sole purpose is to define the current flight phase. By doing so, the correct events can be thrown. The FSM for the CATS flight computer is set up in the following way:

![](https://github.com/catsystems/cats-docs/blob/main/concepts/v2/fsm_excalidraw.svg)


- Using FreeRTOS, 100Hz...
- <diagram of the system architecture: CLI - sensor readout - state estimation - logging - triggering actions...>
- <data flow diagram>
