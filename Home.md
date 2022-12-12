Welcome to the Study Hero wiki! Here we have documentation on how to play our game, our API, and how our game was designed to ensure clean code (Clean Architecture) and extensibility (SOLID principles). You will also find our future plans for extension here. But first, what is Study Hero?

## Study Hero - A Chill Alternative to Pomodoro Timers
The program is a productivity timer with an adventure game aspect, letting a user designate durations for their work and break sessions (e.g., Pomodoro). After the user has completed the work timer, they obtain loot and upgrades that make the user’s character stronger, getting more loot the longer they have studied (if the user does not finish their session, they will receive less loot). Once the user starts their break session, they have a menu they can access for going to the shop and buying equipment, fighting bosses, changing equipment, or going back to studying.

The character should have stats the user can access that show how strong they are and what equipment they have. These stats determine their ability to defeat bosses. The user should be able to change the timer settings to match how much time they want to study and save their progress if they want to keep how long they’ve studied for using the program.

## Gameplay (Scenario Walkthroughs)

### Main Menu
The game begins with a screen that asks you whether you want to **start a new game** or **load an existing game**.

[insert screenshot]

### Setting the Timer
Once an option is picked, you will be asked to set a **custom timer** or choose one of the **preset timers**. Once you start a timer, your study session begins. Go be productive!

[insert screenshot]

### Break Menu
Once the study session is over, the break time begins - this is when you can **go to the shop to buy things** to prepare for boss fights, **check your stats**, **equip or unequip items from your inventory**, and, once you're ready, **fight the boss**. 

[insert screenshots for break menu, shop menus, inventory menu, and stats display with brief captions for each]

### Fighting the Boss
For now, the only mini-game we have is a boss fight in the essence of a rock-paper-scissors game. However, we hope to extend this to more mini-games, including other kinds of bosses that can be fought in different ways (see **Future implementations**). For now, the game works in the following way:

On each turn, you can stab, slash or block the boss's attacks, and the boss can do the same. A stab beats a slash, a slash beats a block, and a block beats a stab. The person with the superior move inflicts damage on the other person. Both the player's and the boss's damage are scaled according to the player's level, which increases once a boss is defeated. The player's damage can also be increased by equipping new inventory items before the fight, or by using consumables during the fight. If the player and the boss both have the same move, they both take damage in that turn. The game ends once one of their HP becomes zero. Just like damage, the maximum HPs of both the player and the boss also increase with level.