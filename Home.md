Welcome to the MonkeyMania wiki!
#What is it?

A monkey's flight for survival in an endless scrolling game. Jump from rope to rope, avoid flames and score bonus points and life along the way.  

#What do you need to do?

* Swing from rope to rope to escape the wildfire consuming the forest.  
* Time your jumps to get to the next rope without falling to the ground. Also, avoid staying in one place for too long.  
* Try not to get caught in the flares.  
* Try to knock over buckets to slow down the inferno and gain bonus points!  

#What you get?

* Extremely simple and intuitive controls.  
* Varied difficulty. Ropes are generated dynamically, with variable length and position. This demands jumps to be made to different positions at different times.  
* Artifacts. Spawned at random intervals and times to award bonus points and extra lives!  

#Main Game Components

##Monkey

* An animated sprite with a dynamic physics body.  
* Impulse is applied on it based on user swipes. Swipe gestures are captured and their velocities calculated to ascertain the magnitude and direction of the impulse applied on the monkey.  

##Ropes

* Flexible physics element created by piecing together multiple smaller rope elements. Every pair is connected by a pivot joint and a rotary limit joint. Ideally a dampened spring joint should also be applied.  
* Initially initiated without rotation enabled to prevent stress on constraints when scrolling takes place. 
* Instantiated with variable length at various difficulty levels.  
* Code extensible to allow any number of segments to be added to make the rope look more realistic. However tradeoff between performance and design is to be considered and the previously mentioned spring joint becomes indispensable when working with larger number of rope segments.  
* Monkey is not allowed to stay on a single rope for more than 9 seconds. Loses life if it exceeds the time limit.  

##Buckets

* Simple animated element coupled with a particle system to simulate water. Toggled by collision with monkey.  
* Does 3 things:  
               a) Puts out the flares for 10 seconds.  
               b) Gives player extra bonus points whose magnitude varies according to the difficulty level.  
               c) Contributes towards getting extra lives.  
* Designed to appear randomly. However, chances of appearing is inversely proportional to the difficulty level.

##Flares

* Particle effect to simulate bursts of flame. Monkey loses life if it comes in contact with an active flare.  
* Designed to appear with greater frequency and numbers as the game progresses.  
* Flares designed to be active for 2 seconds in every 8 second window, unless a bucket has been toggled.
