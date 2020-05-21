## Week 14

### 2020/04/03

1.

## Week 17

### 2020/04/23

1. Realised I had forgotten to log stuff in my logbook until this point, don't know why that happened but it is what it is. Previously I worked on adding gravity to the ball, making the paddle and making the paddle moveable.
2. Basically redid everything I did last time, created a class for the paddle and it is now updated and drawn outside of the Graphics class. It is also "coloured" inside its own class now, i.e. there's an array in Paddle with the color of each pixel in the paddle instead of that being in the Sprite class.
3. Changed how the paddle is moved, implemented Magnus' code for this (also used some of his code for the other parts of Paddle, especially the boudning box stuff which I implemented today).
4. Cleaned up the code a bit, removed **a lot** of unnecessary comments and listeners.
5. Started working on making the ball a separate object to be able to implement collision detection between it and the paddle.

### 2020/04/24

1. Cleaned up the constructor by refractoring parts of it into methods.
2. Implemented code for collision detection and for moving the ball. Tried to make the ball be affected by gravity but that resulted in an "index out of bounds exception" when the ball got to the bottom of the screen.
3. Realised that the ball needed to bounce more when it collides with the paddle so I increased the y-velocity it gets on collision.
4. Centered the ball and the paddle vertically on the screen.

## Week 19

### 2020/05/07

1. Started working on fixing the issue of the ball falling out of the screen and causing an index out of bounds exception. Realised that this occured because the ball moves in between collision-checks which meant that it could not be colliding with the rectangle at one check, then move so that the bottom part of the ball is outside of the screen and thus inside the rectangle. This would of course trigger a collision but when the ball was then drawn the function would try to change pixels outside of the window. My solution for this is to not use the Rectangle collision system but to instead check if the balls current position plus it's velocity  would result in a collision. If so, the ball's y-value is set such that the bottom part of the ball touches the rectangle, after which the ball bounces upward. This ensures that the ball never falls below the screen.
2. Started working on detecting a collision in the horisontal plain so that the ball only bounces if the ~rectangle~paddle is below it. This will be done by comparing their respective x-values in different ways.
3. Had my electricity cut off so couldn't do all the work I wanted to do.

### 2020/05/08

1. Updated the collision detection system. It now first checks if the ball will reach the ~rectangle~paddle vertically when it is moved and then checks if the ball will collide with the paddle horisontally. If both conditions are met the ball bounces upward, otherwise the ball continues moving as usual or the game is stopped depending on if the ball is about to collide vertically with the paddle or not.
2. Added a way to stop the game from within the Ball-object. If the ball will collide vertically with the paddle but misses it horisontally a variable in the ball is set to true which the Graphics object checks each update. If the variable is true, Graphics stops the current thread from running.
3. Cleaned up the code a bit by removing redundant parts and making certain variables final.
4. Solved the bug with the ball morphing into itself when falling AND a previous bug where the ball flickered when it wasn't moving by stopping the draw function from drawing pixels with a transparent value. This also made me learn about bitwise shifting which is a really niche but incredibly useful way to compare certain parts of numbers. Also accidentally learned that there are more compound assignment operators than I thought, such as `%=` and `/=`, these will come in handy for me in the future.

## Week 20

### 2020/05/14

1. Added a check to determine how to change the ball's x-velocity depending on where it collided with the paddle.
2. Refactored what I did because it was really messy.
3. Made the paddle move a lot faster than before.
4. Implement a change to how the ball collides with the wall, it now checks if it will go outside of the screen's with the next time it moves. If it will, it bounces off the wall with a smaller x-velocity than it hit the wall with.

### 2020/05/15

1. Implemented a new way to make a circular sprite using the unit circle's equation.
2. Started working on a new collision detection system.

## Week 20

### 2020/05/21

1. Clean up the code by removing redundant commented code and unused variables. Also converted some variables to type `final` and made some variables local.
2. Changed the title of the window to "Bounce-a-ball".
3. Commented the code better.
4. Started using a proper colour scheme.
5. Packaged the program as a `.jar` file.
6. Reformatted the code.