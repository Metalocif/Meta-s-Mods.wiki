
# Status

The Status library adds various status effects to the game, inspired by Pokemon, EBF, and various RPG.

To use this library in your mod, write `require(mod_loader.mods[modApi.currentMod].scriptPath .."libs/status")`. You should not assign the result of that `require` function to a variable.

&nbsp;

## Version 2.0 (25/01/2026)

- Thanks to the magic of metatables, status effects interactions are all implemented in one place, preview icons display automatically, and syntax is much simpler! Make sure to use it.
- The new syntax is damage.iStatus = EFFECT_CREATE / STATUS_REMOVE, the same way you would use a vanilla status effect. However, because some status effects are not simple booleans (eg. Sleep takes as argument a number of turns), you need to use different values for several status effects. Essentially, boolean effects use this syntax, status effects that take one value use this value (and are removed by assigning 0 to the iStatus field), and status effects that take two values or more take a table.
- To apply something simple like Toxin, you'd write damage.iToxin = EFFECT_CREATE; to remove toxin, you'd write damage.iToxin = STATUS_REMOVE.
- To apply something less simple like Targeted, you'd write damage.iTargeted = value; to remove it, the value would be STATUS_REMOVE.
- To apply something with several arguments like Weaken, you'd write damage.iWeaken = {amount = 2, recoverPerTurn = 1}. However, you can also write damage.iWeaken = 1 (in which case amount is 1 and recoverPerTurn defaults to 0).
- **Note that the metatable magic overwrites the SpaceDamage's sScript and sImageMark fields, so don't use those.**


&nbsp;

## Which status effects exist?


- **Alluring**, which makes Vek want to be adjacent to this pawn.
- **Amplifier**, which boosts friendly units that get damaged next to this pawn.
- **Blind**, which prevents a Vek from seeing anything past two tiles when considering where to move and attack. Blind mechs cannot target tiles more than two tiles away from them.
- **Bloodthirsty**, which makes a Vek prefer attacking units over buildings.
- **Bonded**, which makes a pawn damage all other bonded units when dealt damage once per turn.
- **Chill**, which, when applied to a chilled target, freezes it. Removed when the pawn is frozen or on fire.
- **Confusion**, which reverses the scoring function of Vek; they will go for the worst thing (typically attacking allies) instead of the best. Note that extremely bad results (typically stepping on pods) will not be chosen from confusion (it only flips the score if greater than -50). On a mech, they will move to a random destination at the start of the player's turn.
- **Dodge**, which can only be applied to Vek. Stacks up to thrice. A Vek with Dodge will leap/walk/burrow/teleport out of the way of incoming attacks.
- **Doom**, which kills the pawn after Vek attacks if HP <= Doom stacks.
- **Dreadful**, which prevents Vek from queueing attacks next to this pawn and makes them want to be not adjacent to this pawn.
- **Dry**, which makes a unit take 1 damage when Fire is applied to it. Cancels out Wet. Cancelled by the Rain weather.
- **Glory**, which makes a mech's weapons fully upgraded and a Vek's weapons the boss version.
- **Guardian**, which heals friendly units that get damaged next to this pawn.
- **Hemorrhage**, which reverses healing. Removed by fire.
- **Infested**, which causes the pawn to die after a certain number of turns. Removed by damage, fire, and acid.
- **Leech Seed**, which heals the unit that applied it by 1, draining the unit it is applied to. Removed by fire.
- **Necrosis**, which prevents a pawn from healing by setting its max health to its current health at the start of each turn.
- **Oppressed**, which damages a pawn each turn and turns their tile to lava on death. Can be removed by killing a source pawn if specified.
- **Powder**, which deals 1 damage to the pawn and adjacent tile if the pawn is on fire.
- **Reactive**, which removes acid and smokes adjacent tiles if the pawn has acid.
- **Repulsive**, which pushes adjacent tiles when dealt damage.
- **Rooted**, which immobilizes the unit and either heals it, damages it, or neither. Removed by fire.
- **Shatterburst**, which frees a frozen unit by damaging adjacent tiles.
- **Shocked**, which causes the unit to flip its attack direction when damaged, and clears queued actions if applied a second time. On a mech, the second application of Shocked causes Sleep for a turn.
- **Sleep**, which prevents a unit from acting. Removed when the unit takes damage.
- **Targeted**, which makes a pawn more interesting to hit for Vek.
- **Tough**, which stores damage dealt above a threshold. Pre-environment, heal for all damage stored.
- **Toxin**, which damages a unit for its missing health after enemy actions; if this kills, it spreads to adjacent units. Removed by acid.
- **Weaken**, which weakens the Vek's weapons by a given amount. A secondary amount can be used to change the amount of weakening over time, letting you create "-5 damage next turn", "-2 damage forever", "-3 damage, gradually recover", "-1 damage, gradually worsen" with the same function. The last argument lets you make it into a status that prevents a total amount of damage, eg. "prevents the next 5 damage this unit would have dealt".
- **Wet**, which cancels out fire and the Powder status. Wet + Chill also freezes. Wet + Shocked clears queued actions. Cancelled by Dry and the Sun weather.

&nbsp;

## How do I apply them?

Use the same syntax you would for vanilla status effects: `damage.iChill = EFFECT_CREATE` or `damage.iChill = STATUS_REMOVE`. For status effects that take a single argument besides the pawn's ID, you can replace EFFECT_CREATE with the argument; for instance, `damage.iBlind = 2` applies Blind lasting 2 turns. You can also pass an entire table: `damage.iWeaken = {amount = 2, recoverPerTurn = 1}`.

Alternatively, use the Status.Apply[status name] function. Different functions take different arguments, but the first argument is always the ID of the pawn you want to apply the status to. Status.Apply lets you pass more arguments, but does not automatically add image marks and previews.

- `ApplyAlluring(id, amount)`: amount determines how much to add to the target score of adjacent tiles. Default is 10.
- `ApplyAmplifier(id, turns)`: turns determines the number of turns the effect lasts. Default is 1.
- `ApplyBlind(id, turns)`: turns determines the number of turns the effect lasts. Default is 1.
- `ApplyBloodthirsty(id, amount)`: amount determines how much to add to the target score when this unit targets an enemy. Default is 10.
- `ApplyBonded(id)`: no other arguments. Note this refreshes the status, so it can be triggered twice in one turn.
- `ApplyChill(id, clearQueued)`: if clearQueued is 2, it will clear the Vek's queued action. Default is nil (won't happen). Note that, if your script runs through a SpaceDamage that deals damage, it would freeze the target before damage is dealt; run it through runLater.
- `ApplyConfusion(id, turns)`: turns determines the number of turns the effect lasts. Default is 1.
- `ApplyDodge(id, amount, distance, movementType, smart, onlyIfAligned)`: amount is the distance a dodge can cover. Default is 1, max 3. Movement type is either Walk, Leap, Burrow, or Teleport, defaulting to Walk. Smart is a boolean which determines whether the pawn will try to move to a tile where their queued attack is still useful. OnlyIfAligned, if true, prevents the pawn from dodging attacks from attackers that do not share a row/column with it, and force the dodge to be directly away from the attacker.
- `ApplyDoom(id, amount)`: amount is the number of Doom stacks. Default is 1.
- `ApplyDreadful(id, amount)`: amount determines how much to add to the target score of adjacent tiles. Default is -10.
- `ApplyDry(id)`: no other arguments.
- `ApplyGlory(id, turns)`: turns determines the number of turns the effect lasts. Default is 1.
- `ApplyGuardian(id, turns)`: turns determines the number of turns the effect lasts. Default is 1.
- `ApplyHemorrhage(id)`: no other arguments.
- `ApplyInfested(id, turns)`: turns determines the amount of turns after which the pawn will die. Default is 1.
- `ApplyLeechSeed(id, source)`: source is the ID of the pawn that will be healed when this unit is drained. Defaults to the ID of Pawn, the currently highlighted pawn.
- `ApplyNecrosis(id)`: no other arguments.
- `ApplyOppressed(id, source, amount)`: source is the ID of the pawn that, when killed, clears this status. amount is the damage per turn. Source defaults to -1 (cannot be cleared) and amount to 1.
- `ApplyPowder(id)`: no other arguments.
- `ApplyReactive(id)`: no other arguments.
- `ApplyRegen(id, amount)`: amount is the amount of healing done every turn. Default is 1.
- `ApplyRooted(id, amount)`: amount is the amount of damage done every turn. Can be negative, in which case it heals, or can be 0. Default is 0.
- `ApplyShatterburst(id)`: no other arguments.
- `ApplyShocked(id, doFirstFlip)`: if applying Shocked with a weapon that deals damage, you want doFirstFlip to be falsy, otherwise you want it to be truthy.
- `ApplySleep(id, turns, addTurns)`: turns determines the number of turns the effect lasts, default is 1. If addTurns is truthy, will add turns to the current turns of sleep if the target pawn is already asleep, default is nil. 
Sleep will apply, if it exists, the pawn's custom sleep animation, which should be named "MyPawn_sleep", otherwise it will apply a basic custom anim like other status effects. Sleep can manage a second sleep animation for the same pawn, which should be named "MyPawn_special_sleep". This lets you do skills that cause a "recharging" animation that works like sleep, yet won't be used by other moves that would put the pawn to sleep.
- `ApplyTargeted(id, amount)`: amount determines how much to add to the target score when a Vek targets this unit. Default is 10.
- `ApplyTough(id, threshold)`: threshold is the amount above which damage dealt is stored. If threshold is 2 and the Tough pawn receives 5 damage, they will heal by 3 pre-environment. Default is 1.
- `ApplyToxin(id)`: no other arguments.
- `ApplyWeaken(id, amount, recoverPerTurn, recoverOnDamage)`: amount determines the amount of damage to subtract from the Vek's weapons. recoverPerTurn is the amount to recover per turn, can be negative. If recoverPerTurn is truthy, the amount of weakness will be lowered by the base amount of damage the base weapon would have dealt to units and buildings - an Alpha Crab weakened by 7 that hits two buildings would recover 6 weakness. Ignores all effects that alter damage such as shields, armor, boost, or acid.
- `ApplyWet(id)`: no other arguments.

Example: `ret:AddScript(string.format("Status.ApplyBonded(%s)", Board:GetPawn(p2):GetId()))`

&nbsp;

## How do I check for them?

Use the function `GetStatus(id, status)`. To check whether a pawn is asleep, you'd write `GetStatus(pawn:GetId(), "Sleep")`. This does not return a boolean, but rather the relevant value, if any. For sleep, this returns the number of sleep turns left, for rooted the damage taken every turn, and so on.

&nbsp;

## How do I remove a status effect?

Use the function `RemoveStatus(id, status)`.

&nbsp;

## Any other miscellaneous functions?

`List()` returns the list of all status in this mod, which lets you easily iterate on the tables: `for _, status in Status.List() do mission[status.."Table"][id] = ...`. Also takes as argument a pawn's ID. If provided, it will list all status on that pawn.

`Count(id)` returns the number of status from this library on the pawn.

The Apply functions will look for a pawn table's field named [StatusName]Immune on application. If you apply Sleep to a pawn and its table has a truthy value for SleepImmune, the pawn will not fall asleep. If the pawn is a mech and its pilot's table has a field named [StatusName]Immune, same result.

`IsImmuneTo(pawn, status)` returns whether a given pawn is immune to a status. You can also write `IsImmuneTo(id, status)`, in which case the function will look for a pawn with that id.

`Overheal(id, amount)` will heal a pawn with the given id by that amount. If the healing would exceed the pawn's max health, they gain max health instead. This is reapplied through hooks when necessary (often).

## Hook/Event?

Use the CustomAnim library's event. You can use this to make passive weapons that trigger when a status is applied.

```lua
local function onPawnAnimationAdded(pawnId, animId, suffix)
    if animId == "StatusWet" then LOG(Board:GetPawn(pawnId):GetMechName().." is wet.") end
end
CustomAnim.events.onPawnAnimationAdded:subscribe(onPawnAnimationAdded)