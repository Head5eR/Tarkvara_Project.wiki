# Ambush-system:
Every turn on the map there is a chance of being attacked by random Monster.
Chance is calculated by the next formula:
Base chance + distance from the entrance (but not larger than 0.3) + n steps * base increment

Example:
10% + (30% * distance from entrance / length of labyrinth) + 10 * 1% 

The farther you are from the entrance - the wider is possible Monster Modifier range

Example:
Distance of 1/3 of labyrinth length -> Only monsters with Modifiers Weak, Medium are generated
Distance 2/3 -> Monsters with Modifiers Medium, Strong, Dangerous are generated
Distance 3/3 -> Monsters with Modifiers Strong, Dangerous, Deadly are generated