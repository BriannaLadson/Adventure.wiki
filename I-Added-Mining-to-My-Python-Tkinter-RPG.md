# I Added Mining to My Python Tkinter RPG

Adventure’s last update was focused on allowing players to generate the game world and move within it. This update was focused on adding a basic mining system.

***

## How Mining Works

<img width="1920" height="1080" alt="Ore Deposits" src="https://github.com/user-attachments/assets/4f328372-6350-4888-9715-5119399bd11d" />

When entering a local map there’s a chance that ore deposits are generated.

This is a setting that can be changed on the world generation screen.

You can also mod new ore deposits into the game with XML files.

If your character is close enough to the ore deposit, you can click on it and they will start auto-mining.

<img width="1920" height="1080" alt="Ore Mining" src="https://github.com/user-attachments/assets/d9ef5ba5-c047-4440-87ab-f5824a9aee1c" />

You’ll notice that a bar in the top right corner will begin to fill up. The higher the character’s mining skill, the faster it will fill up.

<img width="1920" height="1080" alt="Inventory" src="https://github.com/user-attachments/assets/fff55d3a-86a1-41bd-a1f5-1d2fe5357dd2" />

Once full, an ore is added to the character’s inventory.

Ores can also be modded into the game.

<img width="1920" height="1080" alt="Skills" src="https://github.com/user-attachments/assets/e88bffdb-e5c1-4c51-8c71-2f50ed9b3b6e" />

There’s also a skill screen where you can see your character’s current mining level.

***

## What's Next?

As of right now, you can’t really do anything with the ores that you mine. The next step is to allow players to sell items in their inventories in towns.

While there won’t be any buildings yet, I can still mark some of the overworld tiles as towns. Whenever the player enters one of those tiles into the local map, I’ll allow the player to trade items to/from the town’s market using a screen.

While immersion breaking, its a good temporary solution until procedurally generated buildings and shops are implemented.