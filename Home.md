Welcome to my wiki!

My mods include libraries for weather effects and status effects. I'll explain how to use both on this page.




# Weathers

The Weathers library modifies the vanilla SetWeather function to store the weather it applied in a mission variable. It also uses its own logic to make weathers that happen randomly on some islands be created by SetWeather so that the mission variable correctly tracks it.

## Which weathers exist?
- Sun, which makes applying fire cause 1 damage instantly.
- Rain/Acid Rain, which work the same with different graphics; they turn fire into smoke.
- Snow, which applies the status effect Chill from the Status library, but won't consume it. Applying Chill to a chilled target freezes it.
- Hail, which applies Chill to chilled targets, freezing them.
- Sandstorm, which damages pawns, except metallic/rocky ones (looking at ImpactMaterial).

## How to check which weather is ongoing?
GetCurrentMission().Weather returns the current weather.

## How to set a weather?
Weathers:AddWeather(weather, intensity) adds a weather.
weather is a string and can be Rain, Acid Rain, Snow, Sun, Hail, and Sandstorm.
intensity determines the amount of visual effects for most weathers (integer, ignored by Sun, goes from 1 to 5 for Sandstorm and Hail, unknown max amount for the others).
To make a weapon's skill effect change the weather, run the above through a script: ret:AddScript(string.format("Weathers:AddWeather(%q, %s)", "Sandstorm", 2)).

## How to clear the current weather?
Weathers:ClearWeather() does just that.






# Status

The Status library adds various status effect to the game, inspired by Pokemon and various RPG.

## Which status effects exist?

- Alluring, which makes a pawn more interesting to hit for Vek.
- Anti-Heal, which prevents a pawn from healing by setting its max health to its current health at the start of each turn.
- Blind, which prevents a Vek from seeing anything past two tiles when considering where to attack.
- Bloodthirsty, which makes a Vek prefer attacking units over buildings.
- Chill, which, when applied to a chilled target, freezes it.
- Confusion, which reverses the scoring function of Vek; they will go for the worst thing instead of the best.
- Leech Seed, which heals the unit that applied it by 1, draining the unit it is applied to.
- Poison, which deals damage every turn, increasing every turn.
- Roots, which immobilizes the unit and either heals it, damages it, or neither. Roots are removed when the pawn is set on fire.
- Sleep, which prevents a unit from acting.
- Virus, which damages a unit by 1 and spreads to adjacent units.

## How do I apply them?

Use the Apply[status name] function. Different functions take different arguments, but the first argument is always the ID of the pawn you want to apply the status to.
- ApplyAlluring(id, amount): amount determines how much to add to the target score when a Vek targets this unit. Default is 10.
- ApplyAntiHeal(id): no other arguments.
- ApplyBlind(id, turns): turns determines the number of turns the effect lasts. Default is 1
- ApplyBloodthirsty(id, amount): amount determines how much to add to the target score when this unit targets an enemy. Default is 10.
- ApplyChill(id, clearQueued): if clearQueued is truthy, it will clear the Vek's queued action. Default is nil (won't happen).
- ApplyConfusion(id, turns): turns determines the number of turns the effect lasts. Default is 1.
- ApplyLeechSeed(id, source): source is the ID of the pawn that will be healed when this unit is drained.
- ApplyPoison(id, initialAmount, overwrite): initialAmount is the damage dealt the first time poison triggers, default is 1. If overwrite is falsey, it won't overwrite the current amount of poison if this unit is already poison, default is nil.
- ApplySleep(id, turns, addTurns): turns determines the number of turns the effect lasts, default is 1. If addTurns is truthy, will add turns to the current turns of sleep if the target pawn is already asleep, default is nil. 
Sleep will apply, if it exists, the pawn's custom sleep animation, which should be named "MyPawn_sleep", otherwise it will apply a basic custom anim like other status effects. Sleep can manage a second sleep animation for the same pawn, which should be named "MyPawn_special_sleep". This lets you do skills that cause a "recharging" animation that works like sleep, yet won't be used by other moves that would put the pawn to sleep.
- ApplyRegen(id, amount): amount is the amount of healing done every turn. Default is 1.
- ApplyRoots(id, amount): amount is the amount of damage done every turn. Can be negative, in which case it heals. Default is 0.
- ApplyVirus(id): no other arguments.

## How do I check for them?

Use the function GetStatus(id, status). To check whether a pawn is asleep, you'd write GetStatus(pawn:GetId(), "Sleep"). This does not return a boolean, but rather the relevant value, if any. For sleep, this returns the number of sleep turns left, for poison the damage poison will deal next turn, and so on.

## How do I remove a status effect?

Use the function RemoveStatus(id, status).