Here is how SampleApp hardware configuration looks like.

![SampleApp hardware](http://i.imgur.com/NuqMXTO.jpg)

It consists of FEZ Domino, FEZ Mini and FEZ Cobra. All board have a LED connected: Domino green, Mini red, Cobra yellow. All boards have a Nordic wireless module. the communication order is this:

**Domino** ➡️ **Cobra** ➡️ **Mini** ➡️ **Domino** ➡️ **Cobra** ➡️ **Mini** ➡️  etc. 

Domino board has a variable resistor connected that is used to set the delay in transmitting the packets. The **video** shows the SampleApp code running.

[![](https://img.youtube.com/vi/PFHB_yyfSNE/0.jpg)](http://www.youtube.com/watch?v=PFHB_yyfSNE)