A lot of Software is part of the CATS ecosystem. We tried to set it up as modular as possible, but you be the judge. The whole ecosystem can be seen in the image below. The heart piece of the CATS Software is the main processor software. This is also the part, which is explained in detail here. The other software pieces are described in more detail in the other repositories.

***

<p align="center">
  <img src="https://user-images.githubusercontent.com/36957747/192764910-45908008-b8c1-4241-a1eb-a34fae13c650.png" width="600">
</p>

***


## Main Processor Software
This software reads out the sensors, communicates with the telemetry software, estimates height, velocity and orientation of the rocket, logs all relevant data and triggers the events which were configured (Drogue, Main and much more). It is also the software which has the interface to the personal computer over USB.

## Telemetry Software
This software builds the link between the main processor and the groundstation. It is transparent for the main processor software.

## GUI
This software is built using node.js and gives you an alternative to the command line interface. It actually makes use of the command line interface implemented on the main processor software and just wraps it nicely.

## Plotting Software
This software is implemented using python and creates nice .html files from the flight data.

## Simulation Software
This software is currently being developed and can be seen as the system tests for the main processor software. It is being developed currently and will, hopefully soon, be able to test the whole CATS code automatically.
