Welcome to the Memory wiki!

To calculate the games score we used this equation:

time: time left at the moment of completion
level: level you completed
errors: errors you made
advancedMode: 1 if activated, 0 if not

puntuation = ((10 + ((time+5)^(level/2)) - (errors**(1/2) * 5))) * (0.5 * advancedMode)


This algorithm prioritizes the time you got left and the level you are in.
