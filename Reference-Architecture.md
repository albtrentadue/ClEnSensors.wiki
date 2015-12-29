# High Level Overall Architecture

The image below describes the high level architecture to be implemented by **ClEnSensor**.
It is a typical distributed sensor star-topology network enabling smart reporting and control either locally or via Internet.

![HLArch.png](images/HLArch.png)

# Target Architecture (for v1)

**ClEnSensors** is a 4-tier architecture having the following main nodes
* Local Sensor/Actuators Nodes
* Local Control Node
* Management Server Node
* Local/Remote Client Node

## Software Deployment

**Local Sensor Nodes** are kept as much simple as possible to move the application logic towards the server side where more flexible and powerful sw components are available. Thus, Local Sensor Nodes are intended to be simple board controllers (like **Arduino**, for example) with simple command/response SW paradigm.

Image below shows the **Control Node** SW deployment

![ControlNodeSW.png](images/ControlNodeSW.png)

Image below shows the **Management Server** and the **Local/Remote Client** SW deployment

![ServerNodeSW.png](images/ServerNodeSW.png)

## Sensor-Control Communication Protocol

Follow this link for the Sensor Nodes communication protocol specification

**[Nodes Communication Protocol](Nodes-communication-protocol)**

***

# PoC Architecture

**ClEnSensors** architecure is currently undergoing a Proof of Concept (PoC) process through integration into real use cases. This means that the architecture is currently not covering all the expected functionalities and is not stable.

In the PoC version there is no Control Node. Its functions are merged into the Management Server node

The images below describe the current reference architecture (PoC version).

## PoC Components Deployment

![HLArch_PoC.png](images/HLArch_PoC.png)

## PoC Software Deployment

![ServerNodeSW_PoC.png](images/ServerNodeSW_PoC.png)

***

Copyright Alberto Trentadue - 2015, 2016

"ClEnSensors" is Free Software [licensed GPLv3](https://github.com/albtrentadue/ClEnSensors/blob/master/LICENSE)