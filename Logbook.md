## Week 14

### 03/04/2020

1.

## Week 17

### 23/04/2020

1. Realised I had forgotten to log stuff in my logbook until this point, don't know why that happened but it is what it is. Previously I worked on adding gravity to the ball, making the paddle and making the paddle moveable.
2. Basically redid everything I did last time, created a class for the paddle and it is now updated and drawn outside of the Graphics class. It is also "coloured" inside its own class now, i.e. there's an array in Paddle with the color of each pixel in the paddle instead of that being in the Sprite class.
3. Changed how the paddle is moved, implemented Magnus' code for this (also used some of his code for the other parts of Paddle, especially the boudning box stuff which I implemented today).
4. Cleaned up the code a bit, removed **a lot** of unnecessary comments and listeners.
5. Started working on making the ball a separate object to be able to implement collision detection between it and the paddle.