# Vampires description

## Level 0:
- Vampires have a blood pool instead of the hunger bar. Normal food cannot be eaten  
```
	The size of the pool will increase with level.  
	The health regens as long as there is blood in the pool.  
	Having no blood in the pool will make the vampire slow and fatigued.   
	The blood pool is filled at 10% on (re)spawn.  
```
- Blood is taken by using the drain blood ability on living, non-hostile entities   
```
	Animals give the lowest amount, villagers a decent amount, players the highest.  
	Taking too much blood gives the entity a hurt-over-time (very small damage and duration, but it gets reapplied constantly) effect, "blood-drained" (differently from witchery where it just hurt once).  
	On entities the pool regens naturally over time.  
	On players, to replenish the blood pool, the hunger meter gets drained.  
	When the blood pool is over a certain treshold, the effect stops getting applied.  
```
- Vampires take (11 minus their vampire level) of unblockable sun damage when exposed to sunlight every 1.5s (11 at level 0 to 1 at level 10) 
```  
	When a vampire respawns from death and has no coffin available, a sun ward will be given for 30s, to allow it to find shelter  
	If somehow the day arrives suddenly (Other players sleeping, DE time/weather device...) a sun ward will be given
```
- Vampires attack (2.5% \* their vampire level) faster (0% at level 0 to 25% at level 10. 25% *is a lot*)  
- Vampires take (10% * their vampire level) less damage from most damage sources  
- Vampires take 150% of the original damage from fire and explosions  
- Vampires take 100% damage from bosses, werewolves, vampires and spectres  
- Vampires take increased damage from hunters, depending on their level and what material they used (Wood and Silver are effective)  
- Vampires cannot cross salt barriers  
- Vampires cannot stand near garlic. The closer they are, the slower they become. Getting too close damages them  
- Vampires cannot access the dream world or astral project  
- Vampires cannot use mirrors of any kind (Thaumcraft mirrors too maybe?)  
- Vampires cannot use beds anymore. They use coffins instead, which can be only used during the day to sleep until nighttime  
```
	Not sure how to handle that on servers, maybe offer integration with morpheus.  
```

## Level 1  
- Vampires can now see how much blood a creature has just by looking at it.  
- They can now subjugate animals. They won't run when attacked.  

## Level 2  
- Vampires can spill their blood on wool and leather to build custom made armor  
```
	Dyable.  
	Durability of leather.  
	Protection slightly higher than leather.  
	Not very enchantable.  
	Repairable with blood leather and blood wool.  
	Helmet mitigates sun damage by 10%.  
	Chestplate increases the blood per "drain blood" ability use.  
	Leggings increase speed at night (not during the day, even if not seeing the sun).  
	Boots increase jump height.  
```

## Level 3
- Speed boost (2% per level, max 20%)  
- Ability to toggle night vision. Costs blood everytime it gets refreshed  

## Level 4
- Ability to create a blood reservoir. Can be crafted with any sword.  
```
	Killing a living entity will store a *very small* amount of blood inside.  
	Crafting the (filled) sword with a bottle will give a blood bottle back, and remove some blood from the sword.  
	Blood bottles will refill the pool, but will expire if kept too long.  
	Putting the sword by itself in a crafting grid will allow you to detach the reservoir.  
```
## Level 5
- Strength boost (2% per level, max 20%)
- Sunlight now drains blood instead of just damaging. If no blood is available, normal behaviour occurs

## Level 6
- Vampires can now subjugate villagers. They won't run when hurt, and they won't decrease the player reputation in the village
- Vampires now have the bat swarm effect.  
```
	Activating it will turn the player into a bat swarm that flies towards the block they were looking at.  
	The block can be 32 blocks away max.  
	The vampire only needs line of sight. This means that the smallest gap in a block is sufficient to pass.  
	When reaching the destination, the swarm will turn back into a vampire.  
	Passing through garlic or salt will block the swarm and will terminate the ability.  
	The player has no control over the movements when flying, and is 100% damage immune.  
	Consumes a lot of blood.  
```	


## Level 7
- Vampires can now perform a ritual to claim and unclaim chunks. 
```
	A claimed chunk's biome is changed to a more grim one, where vampires don't take sun damage
	A vampire can only have so many claimed chunks at a time (10 to 16, we'll see)
```

## Level 8
- Vampires can now hypnotize villagers. During the night they will go to the nearest stone blood container and drop half of their blood inside  
```
	Right clicking a filled container will add the blood to the blood pool.  
	The hypnotize effect consumes a lot of blood.
```

## Level 9
- Vampires can now subjugate non-vampire players. A vampire is invisible to a subjugated player
- Grants the "Call casket" ability. A coffin rises from the ground underneath you and closes you in, before disappearing in the ground again.  
```
	The player is then teleported outside their coffin. Requires a valid coffin in the dimension.
```
- Vampires can now access vampiric spells (They cost both MP and blood)  
```
	Drain life  
	:	Damages the *living* target and heal the vampire. Doesn't fill blood.  
	Fog of war  
	:	Creates a very thick fog in an area. Monsters inside won't chase, and all entities become invisible.  
	:	Uses fog for all players inside, and particles for everyone, inside or outside.  
	Eerie presence  
	:	Creates a thunderstorm and makes low tone ghast sounds.  
```

## Level 10
- Vampires can now spread the demonic disease to other player by making them drink their blood and biting them   