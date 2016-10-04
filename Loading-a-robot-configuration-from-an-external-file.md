```c++
#include "Robot.h"
#include "Graphic.h"

int running = 1;

void *simulation(void *ptr) {
    Robot *puma = (Robot *)ptr;

    double t = 0;
    double y = 0;
    while (running) {
        puma->ActuateJoint(2, -0.2);
        puma->ActuateJoint(3, y);
        puma->Update(1);
        y = 0.2*sin(t);
        t = t + 0.01;
#ifdef WIN32
        Sleep(1);
#else
        usleep(1000);
#endif
    }

    cout << "bye\n";

    return NULL;
}

int main(int argc, char **argv) {
    Robot puma(argv[1]);

    puma.SetLogFileName("puma.log");

    pthread_t thread;
    int ret = pthread_create(&thread, NULL, simulation, (void *)&puma);

    Graphic G("Puma");
    G.AddRobot(&puma);
    G.SetGraphicScaling(0.15);
    G.SetOpacity(1);
    G.Run();  // Blocks here until VTK GUI is closed

    running = 0;
    pthread_join(thread, NULL);
}
```