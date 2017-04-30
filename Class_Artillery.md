# **Artillery Class**
This class creates an artillery piece that has a barrel angle and shot force.  The AI will be controlling parameters within this class.

Below are the functions:

### Initialization
When an `Artillery` is created, the force, shot angle, force contact time, and shell weight are initialized at some predefined values.

### Shoot
Calling `shoot` calculates the speed of the shell out of the barrel based on the current force/contact time/weight parameters.  It returns this speed and also the barrel angle.
