Welcome to the ModeliPong wiki!

This repository offers a Modelica model to play pong, the prime father of all video games.
As a controller, two potentiometers can be used which are read by an Arduino.
The enclosed controller.ino features example code to read 2 analog pins and transfer the signals via USB.

The model is discrete but very small, so it should be softly realtime capable ;)
You need the current Modelica_DeviceDrivers library to listen to Arduino. Make sure you adapt the port name, baudrate and sample time.

With the newest OpenModelica, you can simulate this model interactively. Use the enclosed mos file to generate an fmu that can be visualized. Then open it with OMEdit animation perspective.

![](https://github.com/vwaurich/ModeliPong/blob/master/screenshot.PNG)



Remarks:

These use case is pretty experimental and relies on the latest developments. Fell free to ask if things are unclear.

It seems something is wrong either with the model or with OpenModelica event handling. Sometimes, I dont miss the ball when I should.

You can use Dymola as well, just insert a realtime synchronization.

Does anybody have an idea how the score could be counted? (and displayed?)

There is no computer player. You need to play against yourself or your colleagues.
