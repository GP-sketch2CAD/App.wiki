# System Architecture
<br>
Our system consists of an Android part and a server part. Let's first look at how the two parts work together and learn more about the structure of each system <br>

## Overview
<br>
<img src="https://user-images.githubusercontent.com/44011517/170188597-122974b6-234e-4ce1-8b18-303165daca8b.png"  width="50%" height="50%"/>
<br>

Green blocks mean Android system, oragne blocks mean server system, blue blocks mean data type. <br>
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
