The joint slider application listens to a UDP port (hard coded at 12345). Joint values of the robot can be commanded to this port so that it is possible to control the robot remotely.

The data format is extremely simple. The data is composed by array of doubles. As an example, see this Python in this [link](https://github.com/auralius/send-doubles).