# Star Trek LUA port - TOS version
Unlike the other LUA version, this is not a 100% faithful port of the original code. Main changes/improvements:
* All game messages replaced with lines taken from the episodes of Star Trek: The Original Series (hence the name "TOS")
* Course calculations and movement of the ship now implemented with trigonometric functions
* All the game objects (ships, stars, starbases) are now persistent
* A new game balance, new commands to repair the ship (`REP`) and to find a sector (`SEC`), warp engines that can be strained, and starbases with limited resources that can be attacked
* Other minor changes, such as "Sectors" instead of "Quadrants".

## Game Messages
Spock, Scott, Chekov, and the others make a brief appearance in the original game with some occasional messages. I thought it would be fun if  **all** the game messages were not invented by taken from the Star Trek Episodes' original transcripts. So I downloaded all the episodes transcripts of the 3 seasons of Star Trek. Then I opened the game code, and for each message, I searched through the text to find something that the original characters have said, and that can be appropriate. In most of the cases, I was able to use the lines without changing anything. In some cases, I have to adapt a bit, trying to maintain the character style. So now, when you use the phasers, you will read:

`KIRK: Fire phasers, Mister Chekov.` (taken from the episode "Obsession")
`CHEKOV: Main phasers armed and ready, sir.` ("The Trouble With Tribbles")

If Phasers don't damage the Klingons, Checkov will say:
`CHEKOV: Phasers ineffectual, sir.` ("Obsession")

When you use the long-range sensors:
`KIRK: Long-range sensor scan, Mister Sulu.` (episode "The Omega Glory")
`SULU: Sectors surrounding 7,7 charted and examined` ("Who Mourns For Adonais?" adapted a bit)

When you find a Klingon, you will see:
`KIRK: All hands, battle stations. Red alert. I repeat, red alert.` ("Arena")

And so on. Now you can really "hear" the original voices. I find it pretty cool. Maybe I will add some variations, let's see.

## Trigonometric functions
The original game code didn't use any trigonometric functions, probably because `sin()` and `cos()` were not available in BASIC when the original Star Trek game was written. The code uses some clever math tricks to calculate the course between 2 points and the vector of the movement of the Enterprise.

The course calculation is not 100% accurate, but considering the screen is small (only 8x8 cells), the error is negligible. In fact, my torpedoes never missed a target because of this. In any case, I rewrote this part using the arctangent (`math.atan2`, or `math.atan(y, x)` in Lua 5.3 and later). Mostly because I want the code to be safe if I decide to increase the screen size in a new version. There is no impact in terms of gameplay.

Instead, the movement of the Enterprise is heavily impacted by the introduction of trigonometry. Let's see why.
The distance covered by the Enterprise is 8 cell x Warp Speed. For example, when the ship moves to the right at warp speed 1, it covers a distance of 8 cells. A warp speed of 0.5 is 4 cells, and so on. All good until it's a horizontal or vertical movement.
But in the original code, when the Enterprise moves at 45° - let's say north-east - at warp speed 1, it goes 8 cells up and 8 cells right, which is a distance of 11.3, not 8! If it moves north-north-east, something in the middle: 8 cells up and 4 cells right, which is a distance of 8.9. Basically, the Enterprise is faster if the direction is close to 45°.
Rewriting the code, I introduced `sin()` and `cos()` to calculate the movement, so the math is now correct: Warp Speed 1 is always a distance of 8, regardless of the angle.

The gameplay is impacted because, in the original version, when you move at warp speed 1, you always land in another sector. This is not true anymore when you are moving diagonally.

## Persistent Objects
To save memory, the author decided to split the game map into *sectors* (called *quadrants* in the original version - see later) and store only the number of stars, enemy ships, and starbases present in that specific sector. When the Enterprise enters a sector, the program places the required objects in random locations. If there are enemy ships, it also calculates their energy. This is a pretty smart trick; this way, the entire galaxy is stored in an 8x8 array.

The side effect is that when you go back to a sector you have already visited, you will notice that the stars and starbases are in different positions. Even worse, if you have already reduced a Klingon to 1 point of energy, but for some reason, you leave the sector without destroying it, when you go back, you will find a fresh new Klingon ship.

In my version, I introduced a 64x64 array to store every cell of the galaxy. There is also an array of all Klingon ships, with their coordinates, energy level, and even their name. If you leave a sector and later go back to it, you will find the same situation.
More than an improvement to the game, this is more to support future development and additional features (such as Klingons that move from one sector to another to hunt you).

## New game balance and new commands
### Difficulty levels
The game has four levels, from 1 (easy) to 4 (very hard). The default is level 3. I changed how they work:
* **Starbases:** the number is not random any more: 4, 3, 3 or 2, depending on the level. It's the key factor of the difficulty: with fewer starbases, you fight farther from the places where you can repair the ship and refill the energy.
* **Klingons:** from 20-25 on level 1 to 29-34 on level 4 (23-28 on level 2, 26-31 on level 3).
* **Days:** they depend on the number of Klingons, with a fixed ratio for each level: 1.7 days for each ship on level 1 (as in the 1978 game), then 1.4, 1.25 and 1.15 on level 4, plus or minus one day.
* **Klingon ships** have more energy at the higher levels.

You can choose the level, and the galaxy, when you start the game: `lua startrek-tos.lua [seed] [fast] [difficulty=1-4]`, in any order. A number is the seed, so you can play the same galaxy again; `fast` removes the teleprinter delays; `difficulty` sets the level.

### Warp engines
The warp engines have one damage value, like the other systems, but they don't break with any damage:
* **0 to -0.9:** they work normally (warp 8).
* **-1 to -4.9: strained.** The maximum warp goes down by 0.8 for each point: -1 is warp 7.2, -2 is 6.4, -3 is 5.6, -4 is 4.8. The question about the warp speed shows the limit (for example "Warp Speed (0-6.4)?"), and `DAM` shows it next to the engines ("MAX WARP 6.4"). If you ask for more, Scotty says "if we try, we'll overload our own engines".
* **-5 or less: broken.** Only warp 0.2, as in the original game.

A real damage (a Klingon hit or a random event) always starts from -5, then adds the usual amount. A Klingon hit that doesn't damage any system can still strain the engines: there is a 20% chance that it takes 1 to 4 points. Several hits add up, but a strain never goes beyond -4.9, so it never breaks them (the minimum is warp 4). Scotty tells you when it happens, with a line from the episodes.

The engines recover by one point for each day of travel, or with the repairs at a starbase. When broken engines are working again, strained, Scotty tells you the new maximum warp. A broken engine, repaired by the crew with `REP`, goes back to -4 (warp 4.8) only, at 80% of the points above -4 (one stardate at least); the strained engines are not touched, because Scotty nurses them while you travel.
### SEC command
Type `SEC` (or `COM` and then `6`) and enter the sector you want to reach as `row,col`. It is the direction/distance calculator of the 1978 game (`COM 4`), with the starting co-ordinates already written: the ones of your own sector. The distance is already the warp factor, and the course and the warp lead you to the same position of the other sector, not to its centre. It doesn't tell you if there is a star in the way: that part is still yours. It needs the Library-Computer working.

### REP command
In the original game, if you were far from a starbase, the only way to repair the damage was to travel until the systems were fixed. `REP` does the same in one command, at a similar cost in time. Time is precious, so use it as a last resort.

Type `REP`, `REP 2` (the number of the system, as in the damage report) or `REP A` (all the systems). `DAM` only shows the damage report; at a starbase it goes straight on to the repairs, as before.
* **At a starbase** the repair party fixes all the systems in less than a day. Scotty gives you an estimate and asks for permission (Y/N). It works even if Damage Control is broken, but not under attack (see the starbases below).
* **Far from a starbase** you can't repair anything while there are Klingons in the sector. Scotty lists the damaged systems with the time he needs, you choose one (or `A` for all of them, `0` to cancel) and he asks for permission. Repairing one system takes 80% of its damage in stardates; repairing all of them takes the worst damage plus 10%. The time is rounded up to a tenth of a stardate, and it's never less than one stardate. The systems you don't choose stay broken. No random events happen, and it doesn't use energy. If only one system is damaged, there is nothing to choose: Scotty gives you the estimate and asks for permission. If there is a working starbase in the sector, Scotty also reminds you that reaching it would make the repairs much faster.
* **If the estimate is as long as the days you have left**, or longer, Spock stops the repairs: they would be the end of the Federation. (At a starbase, before this rule you could finish the repairs after the deadline and still win.)
* **If Damage Control is broken**, Scotty can't give any estimate. He lists the damaged systems, and you decide without knowing how long it will take: you find out at the end. If you have less than 10 days left, Spock warns you, but you can go on. If the time runs out during the repairs, you lose the mission.
* If the only problem is the strained warp engines, `REP` does nothing: Scotty takes care of them while you travel. Broken engines are brought back to warp 4.8 only (see the warp engines above).

### Starbases
Starbases are not fortresses any more. Each one has **3000 units of energy** (they are also the power of its shields) and **10 photon torpedoes**. Both are full again each time the Enterprise enters the sector, which takes at least two stardates (one jump to go out, one to come back).

The Enterprise still docks by itself when a move ends in one of the 8 cells around the starbase. There is no command to dock. The shields are dropped, and their energy goes back to the ship.
* **No Klingons in the sector:** the starbase gives the ship what it has left: energy up to 3000, torpedoes up to 10. If the starbase has less, that's all you get.
* **Under attack (emergency docking):** the starbase gives 300 units of energy and one torpedo, once. If the phasers and the photon tubes are both broken, its repair party patches the less damaged of the two. To get the help again, you must end a move away from the starbase and then come back.
* **The Klingon hits are taken by the starbase**, with the same calculation as for the Enterprise, taken from its energy. When the energy is gone the starbase goes dark: it doesn't protect, refuel or repair any more, and the Enterprise is on her own. It is never destroyed by the Klingons.
* **When the last Klingon of the sector is destroyed**, and the Enterprise is still docked, the starbase gives what it has left.
* **Damage Control** reports the damage, but the starbase has no repair party to spare under attack: `REP` is refused until the Klingons are gone.
* **Leaving the starbase:** the Enterprise leaves it when you give the `NAV` command, so the Klingons fire on the ship, not on the starbase. If you are docked, under attack, and the shields are down, Spock cancels the command and suggests raising the deflectors first. Moving without shields would be suicide: if the shields can't be raised, the best thing is to stay and fight with the phasers from where you are.
* `STA` shows the shields, the energy and the torpedoes of the starbase.
## Other changes
The original game imagines that the Enterprise is patrolling the entire galaxy, divided into 64 *quadrants*. Each *quadrant* is a portion of space, with usually less than 10 stars, up to 3 Klingon ships, and if you are lucky, a starbase.
Clearly, this doesn't make any sense. The entire galaxy has 100 thousand millions stars. In reality, the game screen is more similar to the definition of "sectors" in the Star Trek lore. According to memory alpha, a sector is:

>a volume of space approximately twenty light-years across. A typical sector in Federation space will contain about 6 to 10 star systems.

So I changed the game's terminology using the word *sector* instead of *quadrant*. Obviously, the Enterprise is not patrolling the entire galaxy, but just a portion of space around 160x160 light-years wide—a bit more reasonable.

Unfortunately, despite this change of scale, the game time doesn't make any sense. The Enterprise can move from one sector to another at warp speed 1, in just 1 day. But Warp Speed 1 is light speed, so the Enterprise would take 20 years to go to the next sector, not 1 day. Simulating the *real* warp speed would change the game too much because warp speed is exponential.


## Version history
The version number and the date are written at the top of `startrek-tos.lua`.

**1.9 - 3 December 2026**
* `REP` in the sector of a starbase: Scotty says that reaching it would make the repairs much faster.

**1.8 - 3 December 2026**
* Starbases have limited resources (3000 energy, 10 torpedoes, full again when you re-enter the sector), take the Klingon hits when you are docked, and go dark when their energy is gone.
* Emergency docking under attack: 300 units of energy and a torpedo, once.
* `NAV` leaves the starbase before the Klingons fire; Spock cancels it if you are docked, under attack, and without shields. No repairs at a starbase under attack.
* `STA` shows the resources of the starbase.

**1.7 - 2 December 2026**
* The warp engines have one damage value: strained from -1 to -4.9 (max warp 7.2 to 4), broken from -5. The crew can only bring broken engines back to -4 (warp 4.8).
* Scotty says when the broken engines are working again.

**1.6 - 2 December 2026**
* `SEC` works like `COM 4`, with the co-ordinates of your sector already written as the starting point.
* No more long decimals in the status report (Lua 5.5).

**1.5 - 1 December 2026**
* Added strained warp engines: some Klingon hits lower the maximum warp (reworked in 1.7).

**1.4 - 1 December 2026**
* When attacked while docking, Sulu now says that the ship is docked, instead of "approaching".
* New closing credits.

**1.3 - 30 November 2026**
* Added command line arguments: seed, `fast` and `difficulty`.

**1.2 - 28 November 2026**
* Added a new `REP` command to repair the damaged systems.
* Repairs at a starbase can't end after the deadline any more.
* Fixed the time at impulse speed: it's now rounded up to a tenth of a stardate (the 1978 code truncated it, so warp 0.099 repaired the ship in no time).
* Fixed the `math.atan2` error on Lua 5.3 and later.

**1.1 - 15 November 2026**
* New game balance: starbases, Klingons, days and Klingon energy for each level.
* Added a new `SEC` command to calculate the course to a sector.
* `TOR` now shows the directions, like `NAV`.
* Clearer message when the ship is stuck because the engines have no power and Shield Control is down.

**1.0 - October 2020**
* First TOS version.

This is now my favorite version, so I will continue developing the TOS one. If you want a more vintage experience, go for the default one.

