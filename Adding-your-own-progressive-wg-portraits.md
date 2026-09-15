## Portrait Guide & Tips


## GML Guide & Tips
Credit to AnnaNomaly for the original Dynamic NPC Portraits (DNP) mod, all that the edited version adds so far is a 'weight' condition alongside the pre-existing conditions that check for location, time and weather.

For the original mod, you can find it [here](https://www.nexusmods.com/fieldsofmistria/mods/535)
And you can find its documentation [here](https://www.nexusmods.com/fieldsofmistria/mods/535?tab=articles)


So here is an example of the rules function from Adeline's Adipose:

```
function adelines_adipose_rules() {
    return [
		{
            npc: "adeline",
            sprite_name: "spr_portrait_adeline_chubby_spring",
            conditions: {
                weight: 175,
				season: "spring"
            },
        }
   ];
}
```

DNP asks for the array of rules structs that your own mod passes back to it.
`npc` is the lowercase name of the npc you want to target
`sprite_name` is the prefix of the weight stage for your sprite, without any expression tag. So in this example, this will replace every instance of 'spr_portrait_adeline_spring_(expression)' with 'spr_portrait_adeline_chubby_spring_(expression)'.
`conditions` determine when your custom portrait will be called in, with `weight` being how much Adeline must weigh before her 'chubby' sprites are shown. `season` is also required for wg mods as just a `weight` condition alone only lets you use 1 set of sprites for all scenarios. Otherwise, beach portraits require the season condition being "summer" but ALSO need a `location` condition of "beach".

Conditions are always checked for from top to bottom, so you must put the highest weight your mod covers FIRST.
Beach, Bathhouse, and Wedding portraits must also be listed before the seasonal sprites.
To give an example of why this is, here's a few custom rules lined up:
```
function adelines_adipose_rules() {
    return [
		{
            npc: "adeline",
            sprite_name: "spr_portrait_adeline_pudgy_summer",
            conditions: {
                weight: 140,
				season: "summer"
            },
        },
		{
            npc: "adeline",
            sprite_name: "spr_portrait_adeline_pudgy_beach",
            conditions: {
                weight: 140,
		        season: "summer"
		        location: "beach"
            },
        },
		{
            npc: "adeline",
            sprite_name: "spr_portrait_adeline_fat_summer",
            conditions: {
                weight: 300,
				season: "summer"
            },
        },
   ];
}

```

In this scenario, imagine Adeline's weight is set to 350.
The game goes to check her rules, starting from the top.
350 is greater than the 140 required for her pudgy sprite, so it applies and stops checking other rules immediately.
The fat sprites rule is never checked for.

In another scenario, say Adeline doesn't meet the requirement for the 'fat' sprites, but is big enough for the 'pudgy' sprites, say 160, AND she's at the beach.
The game starts at the top of the rules, sees that she's big enough for pudgy sprites, and stops checking the rest of the rules.
So, even though we had a set of portraits for the beach, they never got checked because we set the regular summer sprites first.

Thus, an appropriate order for these rules would be:
```
function adelines_adipose_rules() {
    return [
		{
            npc: "adeline",
            sprite_name: "spr_portrait_adeline_fat_summer",
            conditions: {
                weight: 300,
				season: "summer"
            },
        },
		{
            npc: "adeline",
            sprite_name: "spr_portrait_adeline_pudgy_beach",
            conditions: {
                weight: 140,
		        season: "summer"
		        location: "beach"
            },
        },
		{
            npc: "adeline",
            sprite_name: "spr_portrait_adeline_pudgy_summer",
            conditions: {
                weight: 140,
				season: "summer"
            },
        },
   ];
}

```