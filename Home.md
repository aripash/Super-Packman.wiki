Welcome to the Super-Packman wiki!

In this wiki ill explain about the algorithm that plays this game.
when you choose the auto option in the game the game starts a thread that counts 0.1 seconds 
checks which angle he should move the pack man and then repaints the frame.

To choose which angle to choose the algorithm checks first if there are any fruits in sight,
if there are none he will try to create a path between the points of the blocks that he has access to
to get to the fruit that's on the top of the list of fruits left.
after determining which blocks he can move between the algorithm uses the Dijkstra algorithm to choose
the best route to the said fruit.

Because the algorithm checks which angle is the best every 0.1 seconds if he went for a block then after
he gets there he can check for fruits in sight again.

When there are no fruits left the thread ends and the average score is shown on the screen and you can compare
this algorithms score with the rest.

If the algorithm fails it will go to a random point to try and fix itself, this can be caused by the angle 
of its movement.