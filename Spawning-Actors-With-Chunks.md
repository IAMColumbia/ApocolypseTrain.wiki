To spawn something like an Obstacle or enemy within level chunks this needs to be done at runtime due to the nature of our game using actors as levels (idk if there is a better way to do what we want currently)

In the Viewport, You can add the basic Scene component under the Utility category. Put this where you want your actor to spawn and name it something like ActorSpawnPoint. 

![Screenshot 2023-10-29 183444](https://github.com/IAMColumbia/ApocolypseTrain/assets/76492881/048212d4-4148-4111-9988-637f7004c849)

![Screenshot 2023-10-29 183405](https://github.com/IAMColumbia/ApocolypseTrain/assets/76492881/314a6bc2-7561-49fc-82e6-561dc046852c)


In the event graph for your level chunk, you can spawn the actor you want. Make sure you plug the Scene component's WORLD TRANSFORM you created into the spawn transform for the actor you are going to spawn.

![Screenshot 2023-10-29 183415](https://github.com/IAMColumbia/ApocolypseTrain/assets/76492881/e519156c-4835-4aa3-8729-53c8b0b22235)
