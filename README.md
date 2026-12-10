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
- Health, healing, and damage have been overhauled:
  - Health (HP) has been replaced with wind speeds (mph). Health packs are invisible and spawn randomly along lines of latitude where the waters are warm, spaning from the Gulf of Mexico to the west coast of Africa. Max health has been removed so there is no limit.
  - For damage, I was going to make spikes into a prefab that spawns randomly like health packs, but decided to implement two different methods of damage instead.
    - The player takes damage in cold northern waters by automatically having a chance to lose some health whenever they are in a certain range of X and Y position values.
    - The player takes damage when their storm moves over land because I converted Enemy squares into Land squares with a new Land tag to detect collision.
- The storm's sprite spins faster or slower depending on the wind speeds stat, and a new UI element was added saying what category the storm would be classified as based on your current speed stat. The color of the player's sprite & the color of the new UI element are also updated to reflect how fast the player's winds are

## What's the biggest challenge you have so far?

The most challenging changes were making the storm spin & tying the player's health (wind speed) stat to the rotation speed, since I am still learning Unity & C# so I had to look up some things. Other changes were much easier since I was able to implement them by modifying parts of the 2D game that were already made, such as healing and damaging.

## Will you continue working on this assignment? If yes, what might be some changes you will add later?

Honestly, I probably will. It's rare for me to go back to school projects after they're done, but I intentionally made this project one that I'll want to keep working on so I can get the most out of my time at UCF.

Back in 2017, long before I started school at UCF, I made a 2D game on Roblox called "Atlantic Hurricane Simulator" because I was passionately interested in meteorology, and I'm happy to say that game went on to get roughly 8 million plays and even has a small but enthusiastic fanbase that always asks me to keep adding onto it. But after years of using Roblox, I decided it's about time I learn how to use a "real" game engine like Unity, and that's why I'm here at UCF.

The submission I made for this project is very simple and not really anything like my old game. In that game, you don't play as hurricanes, but instead observe them and affect them by directly influencing the environment. It would be very fun to try to develop this project into a full remake of it. I hope that one day, hopefully by the time I graduate, I will feel comfortable enough working in Unity that I can recreate my old projects and maybe even publish a game one day.

## Video
https://www.youtube.com/watch?v=pNgKq3tusMk