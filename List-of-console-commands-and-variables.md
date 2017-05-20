All the contents listed below are all the console commands and variables that Slender Fortress creates and uses.

# Commands
Any command that starts with "sm_" can be executed the same way typing it in chat, but make sure that when typing in the command in chat that you replace "sm_" with the "!" or "/" symbol. Otherwise if you're executing it from the console, just leave it as is.

Some commands use parameters in order to be executed properly, so the commands and their required parameters will be listed.

If in doubt about the parameters of a command while in-game, simply type in only the command name and it will print out instructions on how it should be used.
<table>
<thead>
<tr>
<th align="left">Name</th>
<th align="left">Arguments</th>
<th align="center"><a href="https://wiki.alliedmods.net/Adding_Admins_(SourceMod)#Levels">Access</a></th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>sm_sf2_bosspack_vote</td>
<td></td>
<td align="center">n</td>
<td>(Dev command) start boss pack vote.</td>
</tr>
<tr>
<td>sm_sf2_scare</td>
<td>&lt;name|#userid&gt; &lt;bossindex&gt;</td>
<td align="center">f</td>
<td>Force a boss to scare a player.</td>
</tr>
<tr>
<td>sm_sf2_spawn_boss</td>
<td>&lt;bossindex&gt;</td>
<td align="center">f</td>
<td>Teleport a boss in game at player's aim.</td>
</tr>
<tr>
<td>sm_sf2_add_boss</td>
<td>&lt;name&gt;</td>
<td align="center">f</td>
<td>Force add a boss into play.</td>
</tr>
<tr>
<td>sm_sf2_add_boss_fake</td>
<td>&lt;name&gt;</td>
<td align="center">f</td>
<td>Force add a fake boss into play.</td>
</tr>
<tr>
<td>sm_sf2_remove_boss</td>
<td>&lt;bossindex&gt;</td>
<td align="center">f</td>
<td>Force remove said boss.</td>
</tr>
<tr>
<td>sm_sf2_getbossindexes</td>
<td></td>
<td align="center">f</td>
<td>Display index of all bosses in game.</td>
</tr>
<tr>
<td>sm_sf2_setplaystate</td>
<td>&lt;name|#userid&gt; &lt;0|1&gt;</td>
<td align="center">f</td>
<td>Force a player out/in game.</td>
</tr>
<tr>
<td>sm_sf2_boss_attack_waiters</td>
<td>&lt;bossindex&gt; &lt;0|1&gt;</td>
<td align="center">f</td>
<td>Allow/Disallow a boss from attacking the waiting team.</td>
</tr>
<tr>
<td>sm_sf2_boss_no_teleport</td>
<td>&lt;bossindex&gt; &lt;0|1&gt;</td>
<td align="center">f</td>
<td>Allow/Disallow a boss from teleporting to playing team.</td>
</tr>
<tr>
<td>sm_sf2_force_proxy</td>
<td>&lt;name|#userid&gt; &lt;bossindex&gt;</td>
<td align="center">f</td>
<td>Force a player from waiting team to be a proxy for a boss.</td>
</tr>
<tr>
<td>sm_sf2_force_escape</td>
<td>&lt;name|#userid&gt;</td>
<td align="center">n</td>
<td>Force a player to escape.</td>
</tr>
<tr>
<td>sm_sf2nopoints</td>
<td></td>
<td align="center">n</td>
<td>Disallow client from being selected by the mod to play.</td>
</tr>
<tr>
<td>sm_slender</td>
<td></td>
<td></td>
<td>Display an information menu on SF2 features.</td>
</tr>
<tr>
<td>sm_sltutorial</td>
<td></td>
<td></td>
<td>(Disabled)Toggle sf2 tutorial for the player.</td>
</tr>
<tr>
<td>sm_slupdate</td>
<td></td>
<td></td>
<td>Display SF2 update panel.</td>
</tr>
<tr>
<td>sm_slpack</td>
<td></td>
<td></td>
<td>Display current loaded boss pack(if any).</td>
</tr>
<tr>
<td>sm_slnext</td>
<td></td>
<td></td>
<td>Display current player queue.</td>
</tr>
<tr>
<td>sm_slgroup</td>
<td></td>
<td></td>
<td>Display SF2 group control panel.</td>
</tr>
<tr>
<td>sm_slgroupname</td>
<td>&lt;group name&gt;</td>
<td></td>
<td>Display SF2 group control panel.</td>
</tr>
<tr>
<td>sm_slghost</td>
<td></td>
<td></td>
<td>Toggle ghost mode (allow the player to watch the playing team).</td>
</tr>
<tr>
<td>sm_slhelp</td>
<td></td>
<td></td>
<td>Display SF2 help panel.</td>
</tr>
<tr>
<td>sm_slsettings</td>
<td></td>
<td></td>
<td>Display player's SF2 settings panel.</td>
</tr>
<tr>
<td>sm_slcredits</td>
<td></td>
<td></td>
<td>Display SF2 credits panel.</td>
</tr>
<td>sm_flashlight</td>
<td></td>
<td></td>
<td>Toggle SF2 flashlight (bonded to right mouse click by default).</td>
</tr>
<tr>
<td>+sprint</td>
<td></td>
<td></td>
<td>Toggle player's sprint (bonded to wheel mouse click by default).</td>
</tr>
</tbody>
</table>

## Console variables (Cvars)
The following contents are console variables, which means they cannot be entered as commands in the console or the chat. They have to be either set in the server console, or by using the sm_cvar command.

<table>
<thead>
<tr>
<th align="left">Name</th>
<th align="right">Default value</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">sf2_enabled</td>
<td align="right">1</td>
<td align="left">Enable/Disable the Slender Fortress gamemode. This will take effect on map change.</td>
</tr>
<tr>
<td align="left">sf2_slendermapsonly</td>
<td align="right">1</td>
<td align="left">Only enable the Slender Fortress gamemode on map names prefixed with "slender_" or "sf2_".</td>
</tr>
<tr>
<td align="left">sf2_gracetime</td>
<td align="right">30.0</td>
<td align="left">Duration of grace period.</td>
</tr>
<tr>
<td align="left">sf2_intro_enabled</td>
<td align="right">1</td>
<td align="left">Enable/Disable maps intro.</td>
</tr>
<tr>
<td align="left">sf2_block_suicide_during_round</td>
<td align="right">0</td>
<td align="left">Allow/Disallow players from using suicide commands during round.</td>
</tr>
<tr>
<td align="left">sf2_alltalk</td>
<td align="right">0</td>
<td align="left">Allow/Disallow playing team to see waiting team's chat.</td>
</tr>
<tr>
<td align="left">sf2_player_voice_distance</td>
<td align="right">800.0</td>
<td align="left">The maximum distance RED can communicate in voice chat. Set to 0 if you want them to be heard at all times.</td>
</tr>
<tr>
<td align="left">sf2_player_voice_scale_blocked</td>
<td align="right">0.5</td>
<td align="left">The distance required to hear RED in voice chat will be multiplied by this amount if something is blocking them.</td>
</tr>
<tr>
<td align="left">sf2_player_viewbob_enabled</td>
<td align="right">1</td>
<td align="left">Enable/Disable player viewbobbing.</td>
</tr>
<tr>
<td align="left">sf2_player_viewbob_hurt_enabled</td>
<td align="right">0</td>
<td align="left">Enable/Disable player view tilting when hurt.</td>
</tr>
<tr>
<td align="left">sf2_player_viewbob_sprint_enabled</td>
<td align="right">0</td>
<td align="left">Enable/Disable player step viewbobbing when sprinting.</td>
</tr>
<tr>
<td align="left">sf2_player_fakelagcompensation</td>
<td align="right">0</td>
<td align="left">(EXPERIMENTAL) Enable/Disable fake lag compensation for some hitscan weapons such as the Sniper Rifle.</td>
</tr>
<tr>
<td align="left">sf2_player_shake_enabled</td>
<td align="right">1</td>
<td align="left">Enable/Disable player view shake during boss encounters.</td>
</tr>
<tr>
<td align="left">sf2_player_shake_enabled</td>
<td align="right">255</td>
<td align="left">Maximum frequency value of the shake. Should be a value between 1-255.</td>
</tr>
<tr>
<td align="left">sf2_player_shake_amplitude_max</td>
<td align="right">5</td>
<td align="left">Maximum amplitude value of the shake. Should be a value between 1-16.</td>
</tr>
<tr>
<td align="left">sf2_player_blink_rate</td>
<td align="right">0.33</td>
<td align="left">How long (in seconds) each bar on the player's Blink meter lasts.</td>
</tr>
<tr>
<td align="left">sf2_player_blink_holdtime</td>
<td align="right">0.15</td>
<td align="left">How long (in seconds) a player will stay in Blink mode when they blinks.</td>
</tr>
<tr>
<td align="left">sf2_player_ultravision_enabled</td>
<td align="right">1</td>
<td align="left">Enable/Disable player Ultravision. This helps players see in the dark when their Flashlight is off or unavailable.</td>
</tr>
<tr>
<td align="left">sf2_player_ultravision_radius_red</td>
<td align="right">512.0</td>
<td align="left">Radius of ultravision for playing team.</td>
</tr>
<tr>
<td align="left">sf2_player_ultravision_radius_blue</td>
<td align="right">800.0</td>
<td align="left">Radius of ultravision for waiting team.</td>
</tr>
<tr>
<td align="left">sf2_player_nightvision_radius</td>
<td align="right">400.0</td>
<td align="left">Radius of nightvision for playing team.</td>
</tr>
<tr>
<td align="left">sf2_player_ultravision_brightness</td>
<td align="right">-4</td>
<td align="left">Brightness of ultravision, should be between -10 and -4.</td>
</tr>
<tr>
<td align="left">sf2_player_flashlight_isnightvision</td>
<td align="right">0</td>
<td align="left">Enable/Disable flashlight replacement with nightvision.</td>
</tr>
<tr>
<td align="left">sf2_ghostmode_no_tolerance</td>
<td align="right">0</td>
<td align="left">If set on 1, it will instant kick out the client of the Ghost mode if the client has timed out.</td>
</tr>
<tr>
<td align="left">sf2_ghostmode_check_connection</td>
<td align="right">1</td>
<td align="left">Checks a player's connection while in Ghost Mode. If the check fails, the client is booted out of Ghost Mode and the action and client's SteamID is logged in the main SF2 log.</td>
</tr>
<tr>
<td align="left">sf2_ghostmode_connection_tolerance</td>
<td align="right">5.0</td>
<td align="left">If sf2_ghostmode_check_connection is set to 1 and the client has timed out for at least this amount of time, the client will be booted out of Ghost Mode.</td>
</tr>
<tr>
<td align="left">sf2_20dollarmode</td>
<td align="right">0</td>
<td align="left">Enable/Disable $20 mode.</td>
</tr>
<tr>
<td align="left">sf2_maxplayers</td>
<td align="right">5</td>
<td align="left">The maximum amount of players that can be in one round. The map will override this value if it has a custom players amount value.</td>
</tr>
<tr>
<td align="left">sf2_maxplayers_override</td>
<td align="right">-1</td>
<td align="left">Overrides the maximum amount of players that can be in one round.(This will overrode map's value)</td>
</tr>
<tr>
<td align="left">sf2_anticamping_enabled</td>
<td align="right">1</td>
<td align="left">Enable/Disable anti-camping system for playing team.</td>
</tr>
<tr>
<td align="left">sf2_anticamping_maxstrikes</td>
<td align="right">4</td>
<td align="left">How many 5-second intervals players are allowed to stay in one spot before he/she is forced to suicide.</td>
</tr>
<tr>
<td align="left">sf2_anticamping_strikeswarn</td>
<td align="right">2</td>
<td align="left">The amount of strikes left where the player will be warned of camping.</td>
</tr>
<tr>
<td align="left">sf2_exitcamping_allowedtime</td>
<td align="right">25.0</td>
<td align="left">The amount of time a player can stay near the exit before being flagged as camper.</td>
</tr>
<tr>
<td align="left">sf2_anticamping_mindistance</td>
<td align="right">128.0</td>
<td align="left">Every 5 seconds the player has to be at least this far away from his last position 5 seconds ago or else he/she'll get a strike.</td>
</tr>
<tr>
<td align="left">sf2_anticamping_no_strike_sanity</td>
<td align="right">0.1</td>
<td align="left">The camping system will NOT give any strikes under any circumstances if the players's Sanity is missing at least this much of his maximum Sanity (max is 1.0).</td>
</tr>
<tr>
<td align="left">sf2_anticamping_no_strike_boss_distance</td>
<td align="right">512.0</td>
<td align="left">The camping system will NOT give any strikes under any circumstances if the player is this close to a boss (ignoring LOS).</td>
</tr>
<tr>
<td align="left">sf2_boss_main</td>
<td align="right">slenderman</td>
<td align="left">The name of the main boss (its profile name, not its display name).</td>
</tr>
<tr>
<td align="left">sf2_boss_profile_override</td>
<td align="right"></td>
<td align="left">Overrides which boss will be chosen next. Only applies to the first boss being chosen.</td>
</tr>
<tr>
<td align="left">sf2_difficulty</td>
<td align="right">1</td>
<td align="left">Difficulty of the game. 1 = Normal, 2 = Hard, 3 = Insane.</td>
</tr>
<tr>
<td align="left">sf2_specialround_mode</td>
<td align="right">0</td>
<td align="left">0 = Special Round resets on next round, 1 = Special Round keeps going until all players have played (not counting spectators, recently joined players, and those who reset their queue points during the round)</tr>
<tr>
<td align="left">sf2_specialround_forceenable</td>
<td align="right">-1</td>
<td align="left">Sets whether a Special Round will occur on the next round or not.</tr>
<tr>
<td align="left">sf2_specialround_forcetype</td>
<td align="right">-1</td>
<td align="left">Sets the type of Special Round that will be chosen on the next Special Round. Set to -1 to let the game choose.</tr>
<tr>
<td align="left">sf2_specialround_interval</td>
<td align="right">5</td>
<td align="left">If this many rounds are completed, the next round will be a Special Round.</tr>
<tr>
<td align="left">sf2_newbossround_mode</td>
<td align="right">0</td>
<td align="left">0 = boss selection will return to normal after the boss round, 1 = the new boss will continue being the boss until all players in the server have played against it (not counting spectators, recently joined players, and those who reset their queue points during the round).</tr>
<tr>
<td align="left">sf2_newbossround_interval</td>
<td align="right">3</td>
<td align="left">If this many rounds are completed, the next round's boss will be randomly chosen, but will not be the main boss.</tr>
<tr>
<td align="left">sf2_newbossround_forceenable</td>
<td align="right">-1</td>
<td align="left">Sets whether a new boss will be chosen on the next round or not. Set to -1 to let the game choose.</tr>
<tr>
<td align="left">sf2_timelimit_default</td>
<td align="right">300</td>
<td align="left">The time limit of the round. Maps can change the time limit.</tr>
<tr>
<td align="left">sf2_timelimit_escape_default</td>
<td align="right">90</td>
<td align="left">The time limit to escape. Maps can change the time limit.</tr>
<tr>
<td align="left">sf2_time_gain_page_grab</td>
<td align="right">12</td>
<td align="left">The time gained from grabbing a page. Maps can change the time gain amount.</tr>
<tr>
<td align="left">sf2_warmupround</td>
<td align="right">1</td>
<td align="left">Enables/disables Warmup Rounds after the "Waiting for Players" phase.</tr>
<tr>
<td align="left">sf2_warmupround_num</td>
<td align="right">1</td>
<td align="left">Sets the amount of Warmup Rounds that occur after the "Waiting for Players" phase.</tr>
<tr>
<td align="left">sf2_player_proxy_waittime</td>
<td align="right">35</td>
<td align="left">How long (in seconds) after a player was chosen to be a Proxy must the system wait before choosing him again.</tr>
<tr>
<td align="left">sf2_player_proxy_ask</td>
<td align="right">0</td>
<td align="left">Set to 1 if the player can choose before becoming a Proxy, set to 0 to force.</tr>
<tr>
<td align="left">sf2_halfzatoichi_healthgain</td>
<td align="right">20</td>
<td align="left">How much health should be gained from killing a player with the Half-Zatoichi? Set to -1 for default behavior.</tr>
<tr>
<td align="left">sf2_player_infinite_sprint_override</td>
<td align="right">-1</td>
<td align="left">1 = infinite sprint, 0 = never have infinite sprint, -1 = let the game choose.</tr>
<tr>
<td align="left">sf2_player_infinite_flashlight_override</td>
<td align="right">-1</td>
<td align="left">1 = infinite flashlight, 0 = never have infinite flashlight, -1 = let the game choose.</tr>
<tr>
<td align="left">sf2_player_infinite_blink_override</td>
<td align="right">0</td>
<td align="left">1 = infinite blink, 0 = never have infinite blink, -1 = let the game choose.</tr>