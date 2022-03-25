[Home](Home)

Mountain Guarder comes with a few tools for modding and running your own servers. These include the [MGIC tool](https://mountainguarder.herokuapp.com/itemcreator) and soon-to-be-added game asset editors for custom quests, monsters, projectiles, and shops.

There's one item that can be accessed in-game- Debug tools.
![image](https://user-images.githubusercontent.com/67865358/160037618-79bec0d1-673f-441c-ad38-6d1efd49c247.png)
The debug tool, which is accessible in-game by pressing the backslash key (`\`), allows you to see data that is normally server-side only. It shows:
* Hitboxes (drawn as orange rectangles)
* Minimum bounding rectangles (drawn as orange squares, never rotated)
* Keys and vectors in `Rig` objects (Players, NPCs, Monsters) (drawn as black lines from center of hitbox)
* Aggro ranges (drawn as red circles)
* Aggro targets (drawn as a red line from Monster to target)
* AI paths (drawn as blue lines between pathfinding nodes)
* Entity counts (Ent - total, Mon - Monsters, Proj - Projectiles, Part - Particles
* Extensive Tick and frame times for client and server
* Ping, Server TPS, and FPS