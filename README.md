# Computer as a Medium Final Project
Final project for Computer as a Medium

For this project, I took the 2D starter game and tried to make it into a little hurricane game.
The player can move a storm around the map. If the storm weakens too much from moving onto land or into very cold areas, the player will get a game over.

## Team members & who did what
Vivi Musser - Solo

I listed these changes as either major or minor depending on how big of a change I thought they were, but you might feel differently about which list these changes belong in
### Minor changes:
- Added a background image of the Atlantic ocean
- Replaced the character with a hurricane
- Scripted the hurricane image to rotate (To make this work, I also added a new sprite object inside the player and removed the sprite image from the normal player object)
- Removed the weapon and updated scripts as necessary so there would be no broken code referencing the weapon, and removed the Switch Scene button since its functionality isn't being used

### Major changes:
- Health, healing, and damage have been overhauled: Replaced health (HP) with wind speeds (mph), heals (health pack) and damaging obstacles (spikes) are now invisible and spawn randomly in locations where the water is warmer (heals) or colder (damaging). Spikes have also been made into a prefab. The health pack script has also been updated to remove maximum HP so there is no longer a limit, and the spawn rate of health packs and spikes has been increased to make it more likely the player runs into them. Lastly, the areas of the map that are land cause significant damage to the storm.
  - Update: Changed my mind and got rid of spikes. Instead, the player has a random chance to take damage when they are in a zone of the map I designated as the cold area
- The storm's sprite spins faster or slower depending on the wind speeds stat, and a new UI element was added saying what category the storm would be classified as based on your current speed stat. The player's movement speed is also increased alongside their health/wind speed.

## What's the biggest challenge you have so far?

The most challenging changes were making the storm spin & tying the player's health (wind speed) stat to the rotation speed, since I am still learning Unity & C# so I had to look up some things. Other changes were much easier since I was able to implement them by modifying parts of the 2D game that were already made, such as healing and damaging.

## Will you continue working on this assignment? If yes, what might be some changes you will add later?

Honestly, I probably will. It's rare for me to go back to school projects after they're done, but I intentionally made this project one that I'll want to keep working on so I can get the most out of my time at UCF.

Back in 2017, long before I started school at UCF, I made a 2D game on Roblox called "Atlantic Hurricane Simulator" because I was passionately interested in meteorology, and I'm happy to say that game went on to get roughly 8 million plays and even has a small but enthusiastic fanbase that always asks me to keep adding onto it. But after years of using Roblox, I decided it's about time I learn how to use a "real" game engine like Unity, and that's why I'm here at UCF.

The submission I made for this project is very simple and not really anything like my old game. In that game, you don't play as hurricanes, but instead observe them and affect them by directly influencing the environment. It would be very fun to try to develop this project into a full remake of it. I hope that one day, hopefully by the time I graduate, I will feel comfortable enough working in Unity that I can recreate my old projects and maybe even publish a game.