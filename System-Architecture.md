# System Architecture

<img src="https://user-images.githubusercontent.com/44011517/170032078-329cd545-d8db-4fda-a424-d5703723d1b8.png"  width="50%" height="50%"/>
<br>
(1) : User draws sketch on Canvas through android device <br>
(2) : Canvas delivers sketch data to Manager <br>
(3) : Manager pass to Converter sketch data(raw data) <br>
(4) : Converter return archi object(wall, door, window ...) to Manager <br>
(5) : If user click export button, Exporter wakes up <br>
(6) : Exporter converts to json file <br>
(7) : Json file is send to Server's Communicator by Exporter <br>
(8) : Communicator gets json and pass to Interpreter <br>
(9) : Interpreter reads json and create archi object(wall, door, window ...) <br>
(10): DxfHandler converts archi object to dxf file(CAD file) <br>
(11): Server returns dxf file to user


