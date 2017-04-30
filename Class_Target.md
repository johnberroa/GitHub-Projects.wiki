# **Target Class**
This class creates a target some distance from the artillery.  It also generates training and test data of various distances .  What the functions return is based on which learning algorithm is currently activated.

Below are the functions:

### Initialization
When a `Target` is created, the type algorithm and phase (training/test/etc.) is received.  The target distance and min and max distances are initialized.  It then checks which type of algorithm is activated and if it's an ANN, it creates training, validation, and test data (by called the `generateANNSets` function).  Reinforcement learning initializations is currently not implemented.

### newTarget
Calling `newTarget` generates a target for the artillery to hit.  If an ANN, it returns batches of a certain size from the requested sets (training/validation/test).

### generateANNSets
Calling `generateANNSets` creates the training, validation, and test data sets for the ANN.  It does this by creating three empty arrays of 0s for all three datasets.  It then steps through the set size, putting new randomly generated target distances into each set.  Currently, it steps through and only places one distance in one set, then on the next run step puts a new distance into the next set, and so on.  This can be simplified and will be in later versions.  Lastly, generated distances are checked to see if they have been generated before.  If so, a new random number is generated (and will continue to do so until it hits a new number) in order to prevent overlap between the datasets.