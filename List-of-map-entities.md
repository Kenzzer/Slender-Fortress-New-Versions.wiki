These are the map entities that are used in Slender Fortress. Each entity is listed with their targetname (the 'Name' field with SmartEdit turned on), and their classname.

<h1>Pages</h1>

<h3>sf2_maxpages_# (info_target)</h3>

Sets the number of pages per round on a map. You can have more page spawns than this number, but only this number will spawn. Replace the # sign with the number you want.

<h3>sf2_maxplayers_# (info_target)</h3>

Specifies the number of players per round. This is the same as modifying the sf2_maxplayers console variable.

<h3>sf2_time_limit_# (info_target)</h3>

Specifies the round time limit. If not set, the time limit will use the console variable's value. Replace the # sign with the number of seconds you want.

<h3>sf2_time_gain_from_page_# (info_target)</h3>

Specifies how much time is gained from a page grab. Replace the # sign with the number of seconds you want.

<h3>sf2_page_spawnpoint (info_target)</h3>

A page spawn point. The game will use this entity's position and angles to place a page at this entity's position.

Page spawnpoints can also be put into "groups". Basically, this means that you can put page spawns into one group, and when page spawns are selected, only one page spawn from that group will be chosen. This is extremely useful if you don't want pages clustered at one point in the map and want them more spread out. More information about it below.

**Adding a page into a group:**

If you want to put your page into a "group", simply append the underscore (_) character at the end of the name, then a unique name that identifies that group.

For example: _sf2_page_spawnpoint_room1_

Each page spawnpoint that matches that name will be considered to be put in the "room1" group. When the round starts, only ONE of the page spawnpoints in the "room1" group will be chosen to spawn a page. The other spawnpoints in the group will be ignored.

The group name can be anything, but just make it as short as possible. And the names are case-sensitive, so I also recommend to make the group name all lowercase to make it easier.

If you don't want your page spawnpoint to have a group, just simply put the target name as it is. No underscore character required. It'll be treated as an individual spawn point.

<h3>sf2_page_model (prop_dynamic)</h3>

Place this entity anywhere in the map and the page models will be based off of this entity's model.

<h3>sf2_page_message (game_text)</h3>

Message shown when a page is grabbed. The "Message" field MUST have two "%d" strings in it. They will be replaced with the current page count and the maximum page count, respectively.

For example: _%d out of %d pages collected_. The first %d will be replaced with the current page count, and the second %d will be replaced with the maximum page count.

<h3>sf2_page_music_#-# (ambient_generic)</h3>

Custom music that will replace the default page music/ambience. This entity will only play if the total page amount collected in the round is within the range defined by the two # signs, which are numbers. These numbers are **INCLUSIVE**. It should be self-explanatory at where to put your sound path in the entity.

<h3>sf2_onpagecount_# (logic_relay)</h3>

When # amount of pages have been collected, this entity will fire its Trigger input. Replace the # sign with the number you want.

<h1>Intro Sequence</h1>

<h3>sf2_intro_fade (env_fade)</h3>

A fade that determines the overall duration of the intro sequence of the map (via the Hold Time keyvalue). The game will fade the players' screens in after the intro sequence using data gathered from this entity. Color is supported.

<h3>sf2_intro_text_# (game_text)</h3>

This entity will display text only to RED during the intro sequence, preferably should be used as an introduction to the map name and its author in general.

All sf2_intro_text_# entities will be called in sequence, that is from 1, 2, 3, etc. until the game cannot find any more text entities. Duration of each sequence is determined by the overall display duration of the entity, including duration and fade in/out time. The first sf2_intro_text_# should start with 1.

**TIP:** If you want to have a delay between displaying two text entities (or the beginning), then the text entity after the first text entity should display nothing, while having a specific duration defined.

<h3>sf2_intro_message (game_text)</h3>

Message that appears to players **AFTER** the intro sequence, if any. This should be preferably used to instruct the players on what to do.

<h3>sf2_intro_music (ambient_generic)</h3>

The music that will be used to play during the intro sequence. Self-explanatory as to where you should put your sound path. No other parameters are needed.

<h3>sf2_intro_relay (logic_relay)</h3>

This entity's "Trigger" input will be called when the intro sequence starts. This can be used to trigger anything else that you may desire during the intro sequence.

<h1>Escape Objective</h1>

<h3>sf2_logic_escape (info_target)</h3>

If placed anywhere in the map, players will also be required to reach an exit from the map in order to win via the <em>slender_escape_trigger</em> entity. Also when all pages have been collected, this entity will call its FireUser1 input.

<h3>sf2_escape_trigger (trigger_multiple)</h3>

Players have to touch this trigger in order to escape.

<h3>sf2_escape_spawnpoint (info_target)</h3>

Where players spawn after escaping or winning in general.

<h3>sf2_escape_time_limit_# (info_target)</h3>

How much time is given to escape. This will not add to the current time, rather replace it. Replace the # sign with the number of seconds you want.

<h3>sf2_escape_message (game_text)</h3>

Message shown when you need to escape.

<h3>sf2_escape_custommusic (info_target)</h3>

Tells the SF2 gamemode that this map supports custom escape music. If placed on the map, the game will stop the page music and start playing the escape music.

<h1>Bosses and their mechanics</h1>

<h3>sf2_boss_override_(name) (info_target)</h3>

Forces what the first boss will be per round. Replace (name) with the <em>profile</em> name of the boss you want (not the name defined by the "name" keyvalue in your boss profile).

**NOTE: IF YOU SPAWN THIS ONLY THE BOSS YOU SET WILL SPAWN!**

<h3>sf2_nav_interface (tf_point_nav_interface)</h3>

Place this entity into your map, and send the "RecomputeBlockers" input whenever you open a non automatic door (not linked to a trigger brush, such as the floodgate on slender_underground), or you disable a brush that was previously blocking an area ect... That interface recomputes the block tag on all nav areas, this is important to use so the boss path creation doesn't screw up your map.
In order to use it properly, open your closed door, whatever blocks the way to a new area, and then send the input "RecomputeBlockers" 5 times with 1 second between each input.

<h1>PvP Arena</h1>

<h3>sf2_pvp_trigger (trigger_multiple)</h3>

A trigger which will act as a Player vs. Player zone. People will be able to kill each other with their full loadouts.

<h3>sf2_pvp_spawnpoint (info_target)</h3>

A point that supports the automatic spawning feature of the Player vs. Player feature. Making multiple spawnpoints will make the game choose a random spawn point.

<h1>Miscellaneous</h1>

<h3>sf2_infiniteflashlight (info_target)</h3>

If placed anywhere in the map, the flashlight's battery will never drain.

<h3>sf2_infiniteblink (info_target)</h3>

If placed anywhere in the map, players will no longer be required to blink.
