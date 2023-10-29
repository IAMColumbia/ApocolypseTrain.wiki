To spawn something like an Obstacle or enemy within level chunks this needs to be done at runtime due to the nature of our game using actors as levels (idk if there is a better way to do what we want currently)

In the event graph for your level chunk, you can spawn the actor you want. Make sure you add the CurrentYPos from the GameManagerWSS to the SpawnTransform of the actor you are spawning, or it will spawn at the start of the level. 

![Screenshot 2023-10-29 182436](https://github.com/IAMColumbia/ApocolypseTrain/assets/76492881/29bae9c8-281a-4082-8cca-58993e2019e0)

Here is an example of spawning an obstacle into the scene. Change z value to change height.