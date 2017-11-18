# **Simple Hangman**
The *Simple Hangman* game was created during a Python coding course.  The objective was to create a GUI-less implementation that could deal with double letters, empty inputs, and erroneous inputs.

## The Code
The code starts with the `play` function.  This function, on first run, uses functions to import words (separated by newlines) from a textfile within the same directory as the game script.  It then, again using other functions, generates a list from the words and randomly selects one of them.  It then generates the "game board" by creating a list of "_" (blank spaces).  It then runs play again where the player is asked for a guess.  This guess goes through some conditions and then the player gets feedback.  Lastly, the win or lose condition is met when the `while` loop, which is continually running `play`, ends.

### Input Conditions
Player input is checked for:

* Multiple letters (gives user another chance with no strikes)
* Blank responses (gives user another chance with no strikes)
* Space responses (gives user another chance with no strikes)
* Correct responses
* Wrong responses (gives user a strike)

### End Conditions
Winning is defined by guessing the word correctly.  Losing occurs when 6 strikes are accumulated.