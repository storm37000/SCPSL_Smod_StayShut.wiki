Welcome to the SCPSL_Smod_StayShut wiki!

# `lock_gates_on_countdown: false` MUST be in your config or the plugins main function will not work at all!


### Config
Config Option | Value Type | Default Value | Description
-- | :--: | :--: | --
**`ss_nuke_destroy_doors`** | Boolean | false | Destroy all underground doors when nuke goes off(does not effect surface)
**`ss_autoshut_time`** | Integer | 0 | Auto closes the doors on the 'ss_autoshut_doors' list in x number of seconds, 0 is disabled
**`ss_autoshut_doors`** | String List | GATE_A,GATE_B | List of door names to be automatically shut.
**`ss_doors_stay_shut`** | Boolean | true | Enables/Disables the plugin for multiadmin scenarios.