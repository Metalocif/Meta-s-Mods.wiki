
# Weathers

The Weathers library modifies the vanilla SetWeather function to store the weather it applied in a mission variable. It also uses its own logic to make weathers that happen randomly on some islands be created by SetWeather so that the mission variable correctly tracks it.

To use this library in your mod, write `require(mod_loader.mods[modApi.currentMod].scriptPath .."libs/weathers")`. You should not assign the result of that `require` function to a variable.

&nbsp;

## Which weathers exist?
- **Sun**, which makes applying fire cause 1 damage instantly.
- **Rain**/**Acid Rain**, which work the same with different graphics; they turn fire into smoke.
- **Snow**, which applies the status effect Chill from the Status library to non-chilled pawns. Applying Chill to a chilled target freezes it.
- **Hail**, which applies Chill to chilled pawns, freezing them.
- **Sandstorm**, which damages pawns, except metallic/rocky ones (looking at ImpactMaterial).
- **Fog**, which applies Blind to pawns.
- **Smog**, which applies Poison to pawns.

&nbsp;

## How to check which weather is ongoing?
`GetCurrentMission().WeatherLoc1` and `GetCurrentMission().WeatherLoc2` are the starting and ending locations of the weather.

&nbsp;

## How to check which tiles are affected by the current weather?
`GetCurrentMission().Weather` returns the current weather.

&nbsp;

## How to set a weather?
`Weathers.AddWeather(weather, intensity, startLoc, endLoc)` adds a weather.  
`weather` is a string and can be Rain, Acid Rain, Snow, Sun, Hail, and Sandstorm.  
`intensity` determines the amount of visual effects for most weathers (integer, ignored by Sun, goes from 1 to 5 for Sandstorm/Hail/Fog/Smog, unknown max amount for the others).  
If you omit the last two arguments, the weather will affect the entire board; otherwise, it will be limited to that range, which should be square (otherwise graphics will be ugly).  
The Sun weather always affects the entire board.  
To make a weapon's skill effect change the weather, run this function through a script: `ret:AddScript(string.format("Weathers.AddWeather(%q, %s)", "Sandstorm", 2))`.  
Outside of a script, you could write `Weathers.AddWeather("Rain", 3)` to add rain to the entire board.  

&nbsp;

## How to clear the current weather?
`Weathers.ClearWeather()` does just that.

&nbsp;

## Function In Weather

A cool feature of this library is that it will attempt to run functions defined in the table of pawns under the name FunctionInWeather$WEATHERNAME. Let's say you create a solar-powered mech with in its table the function "FunctionInWeatherSun". Each turn that mech is in the sun, that function would trigger.

Note these functions will only be ran if the pawn is in a tile affected by the weather.

A simple example: `FunctionInWeatherSun = function(id) Board:GetPawn(id):SetBoosted(true) return end,`, written in the pawn's table, makes that pawn boosted when in the sun. Note that this wouldn't work with Vek, whose movement consume the Boosted status.


