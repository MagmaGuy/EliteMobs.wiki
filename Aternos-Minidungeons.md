Aternos has limited access to the server root directory (The folder where your server.jar and plugin folder is located). This is the folder where you would upload the world folders for map based dungeons and the Adventurers Guild Hub. 

This means you will have to work around these limitations.
1) Use [Multiverse-Core](https://www.spigotmc.org/resources/multiverse-core.390/) to create a world folder named exactly the same as the world folder of the Dungeon or the Adventurers Guild Hub
2) Stop your server, delete the contents inside the folder multiverse just created in your server root directory and upload everything inside the EliteMobs map folder that you downloaded into that folder (Just the contents of the map folder not the plugins folder)
3) Start your server back up again. It should be working.