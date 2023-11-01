To add a level chunk there are a few steps

Go to the folder Blueprints > LevelChunks

Right click and create a new Blueprint, when picking the parent class choose BP_LevelChunk, then choose select to create the bp.

![Screenshot 2023-10-29 174743](https://github.com/IAMColumbia/ApocolypseTrain/assets/76492881/3c993cef-89dc-4375-bbd7-81fc2837c259)

When naming but he BP_ prefix before like BP_ChunkName

To get this chunk to randomly spawn while playing the game, open BP_ChunkSpawner

On the left look for the functions category and double click GetLevelChunk to open it

![Screenshot 2023-10-29 175029](https://github.com/IAMColumbia/ApocolypseTrain/assets/76492881/a579a67b-96b7-476f-8ddf-32b90e73413c)

Now you can add a pin to the switch node, drag off of it and SET the local variable ChunkClass. in the drop down choose the BP you just created.

![Screenshot 2023-10-29 174513](https://github.com/IAMColumbia/ApocolypseTrain/assets/76492881/f15d8bf1-3c49-4c35-b0f4-7091a884b33b)

![Screenshot 2023-10-29 175210](https://github.com/IAMColumbia/ApocolypseTrain/assets/76492881/bec74cf4-2059-4e1b-a6c4-492c65955b58)

Now you have to change the integer ChunkVariations to one number higher, so it includes the new pin you just added. 

![Screenshot 2023-10-29 175325](https://github.com/IAMColumbia/ApocolypseTrain/assets/76492881/a4905fe1-3c7b-4f5b-852f-798f39802c46)

![Screenshot 2023-10-29 175330](https://github.com/IAMColumbia/ApocolypseTrain/assets/76492881/086c2948-6f00-42d8-b3bb-601e7a576f0f)

Compile the BP_ChunkSpawner. Test the game and make sure your chunk spawns.

Make sure the collision on floor objects of your chunk are set to WorldStatic, this is to keep enemies bodies from falling through the floor after they die. You may need to change the collision preset to Custom before you can edit this.

![Screenshot 2023-10-31 225950](https://github.com/IAMColumbia/ApocolypseTrain/assets/76492881/fb6d262b-6fda-4485-bc19-5728f456bfdf)


IMPORTANT:

Before editing the chunk you created, let others know you are adding a new one and then commit the changes to chunkspawner. This is to avoid merge conflicts and to allow others to edit the chunk spawner BP while you work on your chunk. 

