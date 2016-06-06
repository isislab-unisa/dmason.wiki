#New Distributed Simulation
In the following guide we provide a step-by-step guide to the process of __simulation parallelization__ of a mason simulation. 

Usually a MASON simulation package is composed by three classes:
* A class that implements the agent simulated by the application
* A class that represents the simulation environment, it
* A class that allows to run the simulations using a GUI

Similarly in D-MASON, the simulation package of a distributed simulation contains the following classes:
* A class that represents the distributed agent
* A class that represents the distributed environment 
* A class to represents the field with GUI in distributed manner 

#Particle model
In this simulation model is an example of 2D particles bouncing around on a grid. When particles intersect, they each choose a random direction to go (including staying put). Particles bounce off the wall and leave trails.

The package Particles is composed by three classes:

* Particle: it implements the agent that will be simulated by the application.
* Particles: it represents the simulation environment: it allows to run the simulation from the command line without using a GUI.
* ParticlesWithUI: it allows to run simulations with a GUI.


#From Particle to DParticle

The original Particle has to implement the Steppable interface and, in particular, the method step(), containing the agent logic. In the same way RemoteParticle is an abstract class that has to implement RemotePositionedAgent, that is the D-MASON interface containing the necessary logic for the distributed agent. Finally DParticle extends RemoteParticle and implements the logic of the agent.

RemotePositionedAgent is parameterized with an Int2D object-type because, in this simulation, the field has this specific type to indicate locations, and allows programmers to set, for each agent, an unique identifier and a field position. A Particle simply contains two integer parameters, xdir and ydir, for setting the initial direction that the particle will move along.

```java
...
public Particle(int xdir, int ydir) {
    public boolean randomize = false;
    this.xdir = xdir;
    this.ydir = ydir;
}
...
```

... [under construction]