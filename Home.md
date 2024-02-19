Welcome to my wiki!

My mods include libraries for weather effects and status effects. I'll explain how to use both on this page.




# Weathers

The Weathers library modifies the vanilla SetWeather function to store the weather it applied in a mission variable. It also uses its own logic to make weathers that happen randomly on some islands be created by SetWeather so that the mission variable correctly tracks it.

## Which weathers exist?
- **Sun**, which makes applying fire cause 1 damage instantly.
- **Rain**/**Acid Rain**, which work the same with different graphics; they turn fire into smoke.
- **Snow**, which applies the status effect Chill from the Status library to non-chilled pawns. Applying Chill to a chilled target freezes it.
- **Hail**, which applies Chill to chilled pawns, freezing them.
- **Sandstorm**, which damages pawns, except metallic/rocky ones (looking at ImpactMaterial).
- **Fog**, which applies Blind to pawns.
- **Smog**, which applies Poison to pawns.

## How to check which weather is ongoing?
`GetCurrentMission().WeatherLoc1` and `GetCurrentMission().WeatherLoc2` are the starting and ending locations of the weather.

## How to check which tiles are affected by the current weather?
`GetCurrentMission().Weather` returns the current weather.

## How to set a weather?
`Weathers.AddWeather(weather, intensity, startLoc, endLoc)` adds a weather.
`weather` is a string and can be Rain, Acid Rain, Snow, Sun, Hail, and Sandstorm.
`intensity` determines the amount of visual effects for most weathers (integer, ignored by Sun, goes from 1 to 5 for Sandstorm/Hail/Fog/Smog, unknown max amount for the others).
If you omit the last two arguments, the weather will affect the entire board; otherwise, it will be limited to that range, which should be square (otherwise graphics will be ugly).
The Sun weather always affects the entire board.
To make a weapon's skill effect change the weather, run this function through a script: `ret:AddScript(string.format("Weathers.AddWeather(%q, %s)", "Sandstorm", 2))`.

## How to clear the current weather?
`Weathers.ClearWeather()` does just that.

## Function In Weather

A cool feature of this library is that it will attempt to run functions defined in the table of pawns under the name FunctionInWeather$WEATHERNAME. Let's say you create a solar-powered mech with in its table the function "FunctionInWeatherSun". Each turn that mech is in the sun, that function would trigger.

Note these functions will only be ran if the pawn is in a tile affected by the weather.

A simple example: `FunctionInWeatherSun = function(id) Board:GetPawn(id):SetBoosted(true) return end,`, written in the pawn's table, makes that pawn boosted when in the sun. Note that this wouldn't work with Vek, whose movement consume the Boosted status.




# Status

The Status library adds various status effects to the game, inspired by Pokemon, EBF, and various RPG.

## Which status effects exist?


- **Alluring**, which makes Vek want to be adjacent to this pawn.
- **Blind**, which prevents a Vek from seeing anything past two tiles when considering where to move and attack.
- **Bloodthirsty**, which makes a Vek prefer attacking units over buildings.
- **Bonded**, which makes a pawn damage all other bonded units when dealt damage once per turn.
- **Chill**, which, when applied to a chilled target, freezes it. Removed when the pawn is frozen or on fire.
- **Confusion**, which reverses the scoring function of Vek; they will go for the worst thing (typically attacking allies) instead of the best. Note that extremely bad results (typically stepping on pods) will not be chosen from confusion (it only flips the score if greater than -50).
- **Doomed**, which deals damage each turn and turns the pawn's tile into lava when it dies.
- **Dreadful**, which prevents Vek from queueing attacks next to this pawn and makes them want to be not adjacent to this pawn.
- **Dry**, which makes a unit take 1 damage when Fire is applied to it. Cancels out Wet. Cancelled by the Rain weather.
- **Hemorrhage**, which reverses healing and gets removed if the pawn is on fire.
- **Leech Seed**, which heals the unit that applied it by 1, draining the unit it is applied to.
- **Necrosis**, which prevents a pawn from healing by setting its max health to its current health at the start of each turn.
- **Poison**, which deals damage every turn, increasing every turn. Cured by healing any amount of HP greater than 0.
- **Powder**, which deals 1 damage to the pawn and adjacent tile if the pawn is on fire.
- **Rooted**, which immobilizes the unit and either heals it, damages it, or neither. Roots are removed when the pawn is set on fire.
- **Shatterburst**, which frees a frozen unit by damaging adjacent tiles.
- **Sleep**, which prevents a unit from acting.
- **Targeted**, which makes a pawn more interesting to hit for Vek.
- **Virus**, which damages a unit by 1 and spreads to adjacent units.
- **Weaken**, which weakens the Vek's weapons by a given amount. A secondary amount can be used to change the amount of weakening over time, letting you create "-5 damage next turn", "-2 damage forever", "-3 damage, gradually recover", "-1 damage, gradually worsen" with the same function.
- **Wet**, which cancels out fire and the Powder status. Wet + Chill also freeze. Cancelled by Dry and the Sun weather.

## How do I apply them?

Use the Status.Apply[status name] function. Different functions take different arguments, but the first argument is always the ID of the pawn you want to apply the status to.
- `ApplyAlluring(id, amount)`: amount determines how much to add to the target score of adjacent tiles. Default is 10.
- `ApplyBlind(id, turns)`: turns determines the number of turns the effect lasts. Default is 1
- `ApplyBloodthirsty(id, amount)`: amount determines how much to add to the target score when this unit targets an enemy. Default is 10.
- `ApplyBonded(id)`: no other arguments. Note this refreshes the status, so it can be triggered twice in one turn.
- `ApplyChill(id, clearQueued)`: if clearQueued is truthy, it will clear the Vek's queued action. Default is nil (won't happen). Note that, if your script runs through a SpaceDamage that deals damage, it would freeze the target before damage is dealt; run it through runLater.
- `ApplyConfusion(id, turns)`: turns determines the number of turns the effect lasts. Default is 1.
- `ApplyDoomed(id)`: no other arguments.
- `ApplyDreadful(id, amount)`: amount determines how much to add to the target score when a Vek targets this unit. Default is 10.
- `ApplyDry(id)`: no other arguments.
- `ApplyHemorrhage(id)`: no other arguments.
- `ApplyLeechSeed(id, source)`: source is the ID of the pawn that will be healed when this unit is drained.
- `ApplyNecrosis(id)`: no other arguments.
- `ApplyPoison(id, initialAmount, overwrite)`: initialAmount is the damage dealt the first time poison triggers, default is 1. If overwrite is falsey, it won't overwrite the current amount of poison if this unit is already poison, default is nil.
- `ApplyPowder(id)`: no other arguments.
- `ApplyRegen(id, amount)`: amount is the amount of healing done every turn. Default is 1.
- `ApplyRooted(id, amount)`: amount is the amount of damage done every turn. Can be negative, in which case it heals. Default is 0.
- `ApplyShatterburst(id)`: no other arguments.
- `ApplySleep(id, turns, addTurns)`: turns determines the number of turns the effect lasts, default is 1. If addTurns is truthy, will add turns to the current turns of sleep if the target pawn is already asleep, default is nil. 
Sleep will apply, if it exists, the pawn's custom sleep animation, which should be named "MyPawn_sleep", otherwise it will apply a basic custom anim like other status effects. Sleep can manage a second sleep animation for the same pawn, which should be named "MyPawn_special_sleep". This lets you do skills that cause a "recharging" animation that works like sleep, yet won't be used by other moves that would put the pawn to sleep.
- `ApplyTargeted(id, amount)`: amount determines how much to add to the target score when a Vek targets this unit. Default is 10.
- `ApplyVirus(id)`: no other arguments.
- `ApplyWeaken(id, amount, recoverPerTurn)`: amount determines the amount of damage to subtract from the Vek's weapons. recoverPerTurn is the amount to recover per turn, can be negative.
- `ApplyWet(id)`: no other arguments.

Example: `ret:AddScript(string.format("Status.ApplyBonded(%s)", Board:GetPawn(p2):GetId()))`

## How do I check for them?

Use the function `GetStatus(id, status)`. To check whether a pawn is asleep, you'd write `GetStatus(pawn:GetId(), "Sleep")`. This does not return a boolean, but rather the relevant value, if any. For sleep, this returns the number of sleep turns left, for poison the damage poison will deal next turn, and so on.

## How do I remove a status effect?

Use the function `RemoveStatus(id, status)`.