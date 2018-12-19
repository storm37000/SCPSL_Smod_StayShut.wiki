Welcome to the SCPSL_Smod_StayShut wiki!

### Config
Config Option | Value Type | Default Value | Description
-- | :--: | :--: | --
~~**`ss_doors_stay_shut`**~~ | Boolean | true | ~~Enables/Disables the plugin for multiadmin scenarios.~~ Set vanilla options **`open_doors_on_countdown`** and **`lock_gates_on_countdown`** to false to prevent doors from locking open on nuke countdown.
**`ss_nuke_destroy_doors`** | Boolean | false | Destroy all underground doors when nuke goes off(does not effect surface)
**`ss_autoshut_time`** | Integer | 0 | Auto closes the doors on the 'ss_autoshut_doors' list in x number of seconds, 0 is disabled
**`ss_autoshut_doors`** | String List | GATE_A,GATE_B | List of door names to be automatically shut.
**`ss_079_blacklist_doors`** | String List |  | List of door names that SCP-079 wont be allowed to open (they can still close these doors, just not open them!).