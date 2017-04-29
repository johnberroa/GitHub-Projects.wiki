# **Physics Class**
This class creates a world environment that follows physical laws.  It is the class in which the projectile motion of the shell is calculated.

Below are the functions:

### Initialization
When `Physics` is created, gravity is initialized, and wind speeds both headwinds and tailwinds as well as air resistance is initialized.  Currently, these is not implemented.

### fGrav
Calling `fGrav` returns the force of gravity on an object.  It takes in the mass and multiplies it by the acceleration of gravity, and then returns this value.

### ballistic
Calling `ballistic` calculates the landing distance of the shell.  It takes in the velocity and angle of the shot, and in one calculation determines the distance it will fly until impacting the ground.  This calculation is based on assumed the height of the launch and ground are equal.  It returns the distance flown.