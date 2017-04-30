# **Artillery AI**
*Artillery AI* is both an environment and an AI.  Basically, it's a physical simulation of ballistics that any learning algorithm can be plugged into in order to see how well such an algorithm learns to hit a target.

## Theory Goals
I would like to be able to see which algorithms perform best in learning a simple physics calculation.  I would also like to see if a pretrained network on controlling, for example, shot angle, can quickly and easily learn how to hit the target if it now controls, say, the weight of shell.  It would be interesting if the pretrained algorithm learns the new control scheme almost instantly if it has already learned "the physics."  Also an interesting experiment would be to add wind, both constant (just another parameter for the network to learn, probably not hard at all) and variable (would need to calculate each positional step in this case).

## Coding Goals
*Artillery AI* is still in development.  However, the goal is to have a robust simulation of projectile motion that has multiple learnable parameters.  I will consider *Artillery AI* complete when I can plug in a reinforcement and ANN algorithm, and learn to hit a target via learning the shot angle.  The environment will be feature complete when I have implemented the ability to change what parameter the network learns, to include:
+ Angle of shot
+ Power of shot
+ Weight of shell  

When importing this file, it is abbreviated as `aal`, for "Artillery Artificial Learning."  Lastly, a GUI is planned but is not needed.

### The Code
The code is intended to create an environment where a learning algorithm can be plugged in.  It uses a quick one line calculation to see where the shell will land.  A world is created by creating a `Physics` class which initiates gravity and the like.  The artillery's shot parameters are entered into the `Physics` environment to see if it hit the target.

The classes are listed below, and the functions within them are described on their respective pages:
+ [Artillery](https://github.com/johnberroa/GitHub-Projects/wiki/Class_Artillery)
+ [Target](https://github.com/johnberroa/GitHub-Projects/wiki/Class_Target)
+ [Physics](https://github.com/johnberroa/GitHub-Projects/wiki/Class_Physics)
+ learningMethodTarget (currently a function without a class)