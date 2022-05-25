# System Architecture
<br>
Our system consists of an Android part and a server part. Let's first look at how the two parts work together and learn more about the structure of each system <br>

## Overview
<br>
<img src="https://user-images.githubusercontent.com/44011517/170188597-122974b6-234e-4ce1-8b18-303165daca8b.png"  width="100%" height="100%"/>
<br>

#### 🟩 Green Blocks
Green blocks mean Android system

#### 🟧 Orange Blocks
Oragne blocks mean server system

#### 🟦 Blue Blocks
Blue blocks mean data type.

#### ⚫ Black Arrows
The black arrows show the portion of the Android app that receives a user's sketch and converts it into an architectural object. <br>
When the user draws a sketch, the data is taken from the canvas and delivered to the manager as an array list of points. <br>
The manager sends this data to the converter to recognize it as a building object and store the recognized building object in the stack. <br>
More details will be covered in the Android system section. <br>

####  🟡Yellow Arrows 
Yellow arrows refer to situations in progress when a user attempts to export. When the user presses the export button, the exporter converts the architectural object into a Jason file and passes it to the server. <br>
When the server receives the json file through the communicator, it calls the interpreter and turns into an architectural object. <br>
At this time, unnecessarily overlapping lines or objects are organized. <br>
When the interpreter has converted all the json files into architectural objects, it calls the dxf handler. <br>
The dxf handler receives an artifact and generates a dxf file. <br>
The generated dxf file is returned to the user. <br>
Let's find out the details later <bR>
<br><br>

## Android
We made the interface into an app because we thought it was advantageous in terms of convenience for users to access the Android app and efficiently recognizing sketches.

## Server (API)
As mentioned above, we implemented the interface as an app, but the part that converts Json into a cAD file was implemented as Python and connected to a server format. If you want to create a different type of interface, you can convert it into a cad file by implementing it only in Json format and passing it to the server. Or if you want to modify it further, please use our code.


![image](https://user-images.githubusercontent.com/44011517/170190826-8ce53b8a-b1c9-4a2c-9c4f-956c0aa433ec.png)

<br>
<br>

The server operates through three main handlers: communicator, interpreter, and dxfhandler
Each process may be used independently.

#### 1. Comunicator
Communicator is responsible for communicating with Android apps.
Our server is simply implemented through socket communication because it is for testing purposes.
For commercialization, it must be developed to communicate using http.
Currently, the server receives the Json file through tcp socket communication.
Hand over the received file to the interpreter.

#### 2. Interpreter
The interpreter plays the most important role, turning the Json file into an architectural object.
The json file has only coordinate and length data on the location of the wall, the location of the door, and the location of the column.
Therefore, in order to draw doors, windows, and columns between walls, you must modify the information on the wall.
If the walls are connected to each other, the lines of the overlapping parts should be arranged.
It is the interpreter's role to organize information until just before the line is drawn in the cad file.

#### 3. dxfHandler
The dxf handler is responsible for converting the information organized by the interpreter into a cad file. To proceed with this process, we used a Python library called exdxf. Since exdxf only supports simple functions that can divide layers and draw lines and curves, we used it to draw doors, windows, and columns.