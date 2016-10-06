```c++
#include "Robot.h"
#include "Graphic.h"
#include "JointSliders.h"

int main(int argc, char **argv) {

    //Robot puma;
    Robot robot(argv[1]);
    robot.SetLogFileName("MyRobot.log");

    vector<Robot *> robots;
    robots.push_back(&robot);
    JointSliders js(&robots);

    Graphic G("MyRobot");
    G.AddRobot(&robot);
    G.SetGraphicScaling(0.15);
    G.SetOpacity(1);
    G.Run();  // Blocks here until VTK GUI is closed

    js.End();
}
```

JointSliders takes vector of Robot as input parameter to allow multiple robots to be used. If we have only one, robot, that this vector contains only one Robot.