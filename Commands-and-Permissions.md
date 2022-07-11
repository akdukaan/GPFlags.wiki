# Commands

## /SetClaimFlag \<flag> [\<parameters>]
Permission: 
- gpflags.command.setclaimflag to set flags
- gpflags.command.setclaimflag.adminclaim to set flags in admin claims
- gpflags.command.setclaimflag.manage to set flags in claims where you have manage trust
- gpflags.command.setclaimflag.edit to set flags in claims where you have build trust

This allows you to set a claim flag for a claim you are standing in. Parameters may be required depending on the flag.

## /SetWorldFlag \<flag> [\<parameters>]
Permission: gpflags.command.setworldflag

This allows you to set a claim flag for an entire world. Some flags may not support this. Parameters may be required by said flag.

## /SetServerFlag \<flag> [\<parameters>]
Permission: gpflags.command.setserverflag

This allows you to set a claim flag for the entire server. Some flags may not support this. Parameters may be required by said flag.

## /SetDefaultClaimFlag \<flag> [\<parameters>]
Permission: gpflags.command.setdefaultclaimflag

This allows you to set a claim flag for all claims (current or future claims). Parameters may be required by said flag.

## /SetClaimFlagPlayer \<player> \<flag> [\<parameters>]
Permission: gpflags.command.setclaimflagplayer

This allows you to set a claim flag for a claim a player is standing in. This can be run from either a player or console. Parameters may be required by said flag.

## /UnsetClaimFlag \<flag>
Permission: 
- gpflags.command.unsetclaimflag to set flags
- gpflags.command.unsetclaimflag.adminclaim to unset flags in admin claims
- gpflags.command.unsetclaimflag.manage to unset flags in claims where you have manage trust
- gpflags.command.unsetclaimflag.edit to unset flags in claims where you have build trust

This allows you to unset a flag in a claim you are standing in. If the flag is set, it will be removed. If a world/server flag is set, this will just negate this flag in the claim.

## /UnsetWorldFlag \<flag>
Permission: gpflags.command.unsetworldflag

This allows you to unset a world flag.

## /UnsetServerFlag \<flag>
Permission: gpflags.command.unsetserverflag

This allows you to unset a server flag.

## /UnsetDefaultClaimFlag \<flag>
Permission: gpflags.command.unsetdefaultclaimflag

This allows you to unset a default claim flag.

## /UnsetClaimFlagPlayer \<player> \<flag>
Permission: gpflags.command.unsetclaimflagplayer

This allows you to unset a flag in a claim a player is standing in. If the flag is set, it will be removed. If a world/server flag is set, this will just negate this flag in the claim. This can be run from a player or console.

## /ListClaimFlags
Permission: gpflags.command.listclaimflags

This allows you to see a list of all flags in a claim you are standing in.

## /AllFlags
Permission: gpflags.command.allflags

This sends a list of all possible flags, along with their flag type (ie: claim, server, world)

## /GPFlags reload
Permission: gpflags.command.reload

This safely reloads the plugin.

## /GPFlags help
Permission: gpflags.command.help

This shows available gpflags commands that you have permission for.

# Additional Permissions

## Flags
Each flag requires permission to use said flag.   
All flags use the `gpflags.flag.<flag>` permission.   
For example, the permission for the NoEnterPlayer flag would be `gpflags.flag.noenterplayer`

For the changebiome flag, you must also give permissions for each biome with the following format `gpflags.flag.changebiome.<biome>`

## Bypass permissions
### For bypassing flags in all cases
- `gpflags.bypass.fly` = Makes you immune to ownerfly and ownermemberfly flags disabling flight when leaving the area.
- `gpflags.bypass.exitcommand` = Makes you able to exitcommand flags.
- `gpflags.bypass.entercommand` = Makes you able to entercommand flags.
- `gpflags.bypass.commandblacklist` = Makes you able to immune to restrictions of commandblacklist flags.
- `gpflags.bypass.commandwhitelist` = Makes you able to immune to restrictions of commandwhitelist flags.
- `gpflags.bypass.noenter` = Makes you able to immune to restrictions of noenter and noenterplayer flags.
- `gpflags.bypass.novehicle` = Makes you able to immune to restrictions of novehicle flags.
- `gpflags.bypass.noflight` = Makes you able to immune to restrictions of noflight flags.
- `gpflags.bypass.nochorusfruit` = Makes you immune to restrictions of nochorusfruit flags.
- `gpflags.bypass.noelytra` = Makes you immune to restrictions of noelytra flags.
- `gpflags.bypass.noenderpearl` = Makes you immune to restrictions of noenderpearl flags.
- `gpflags.bypass.noitemdrop` = Makes you immune to restrictions of noitemdrop flags.
- `gpflags.bypass.noitempickup` = Makes you immune to restrictions of noitempickup flags.
- `gpflags.bypass.nomcmmoskills` = Makes you immune to restrictions of nomccmoskills flags.
- `gpflags.bypass.nomcmmoxp` = Makes you immune to restrictions of nomcmmoxp flags. 

### For bypassing flags in claims you own
- `gpflags.bypass.commandblacklist.ownclaim` = Makes you able to immune to restrictions of commandblacklist flags in your own claims.
- `gpflags.bypass.commandwhitelist.ownclaim` = Makes you able to immune to restrictions of commandwhitelist flags in your own claims.
- `gpflags.bypass.noenderpearl.ownclaim` = Makes you immune to restrictions of noenderpearl flags in your own claims.
- `gpflags.bypass.noelytra.ownclaim` = Makes you immune to restrictions of noelytra flags in your own claims.
- `gpflags.bypass.nochorusfruit.ownclaim` = Makes you immune to restrictions of nochorusfruit flags in your own claims.
- `gpflags.bypass.noitemdrop.ownclaim` = Makes you immune to restrictions of noitemdrop flags in your own claims.
- `gpflags.bypass.noitempickup.ownclaim` = Makes you immune to restrictions of noitempickup flags in your own claims.
- `gpflags.bypass.noflight.ownclaim` = Makes you able to immune to restrictions of noflight flags in your own claims.
- `gpflags.bypass.nomcmmoskills.ownclaim` = Makes you immune to restrictions of nomccmoskills flags in your own claims.
- `gpflags.bypass.nomcmmoxp.ownclaim` = Makes you immune to restrictions of nomcmmoxp flags in your own claims.

### For bypassing flags in adminclaims
- `gpflags.bypass.commandblacklist.adminclaim`
- `gpflags.bypass.commandwhitelist.adminclaim`
- `gpflags.bypass.noenderpearl.adminclaim`
- `gpflags.bypass.noelytra.adminclaim`
- `gpflags.bypass.nochorusfruit.adminclaim`
- `gpflags.bypass.noitemdrop.adminclaim`
- `gpflags.bypass.noitempickup.adminclaim` 
- `gpflags.bypass.noflight.adminclaim`
- `gpflags.bypass.nomcmmoskills.adminclaim` 
- `gpflags.bypass.nomcmmoxp.adminclaim`

### For bypassing flags that are set outside of claims
- `gpflags.bypass.commandblacklist.adminclaim`
- `gpflags.bypass.commandwhitelist.adminclaim`
- `gpflags.bypass.noenderpearl.adminclaim`
- `gpflags.bypass.noelytra.adminclaim`
- `gpflags.bypass.nochorusfruit.adminclaim`
- `gpflags.bypass.noitemdrop.adminclaim`
- `gpflags.bypass.noitempickup.adminclaim` 
- `gpflags.bypass.noflight.adminclaim`
- `gpflags.bypass.nomcmmoskills.adminclaim` 
- `gpflags.bypass.nomcmmoxp.adminclaim`

### For bypassing flags where you have manage trust
- `gpflags.bypass.commandblacklist.manage`
- `gpflags.bypass.commandwhitelist.manage`
- `gpflags.bypass.noenderpearl.manage`
- `gpflags.bypass.noelytra.manage`
- `gpflags.bypass.nochorusfruit.manage`
- `gpflags.bypass.noitemdrop.manage`
- `gpflags.bypass.noitempickup.manage` 
- `gpflags.bypass.noflight.manage`
- `gpflags.bypass.nomcmmoskills.manage` 
- `gpflags.bypass.nomcmmoxp.manage`

### For bypassing flags where you have edit/build trust
- `gpflags.bypass.commandblacklist.edit`
- `gpflags.bypass.commandwhitelist.edit`
- `gpflags.bypass.noenderpearl.edit`
- `gpflags.bypass.noelytra.edit`
- `gpflags.bypass.nochorusfruit.edit`
- `gpflags.bypass.noitemdrop.edit`
- `gpflags.bypass.noitempickup.edit` 
- `gpflags.bypass.noflight.edit`
- `gpflags.bypass.nomcmmoskills.edit` 
- `gpflags.bypass.nomcmmoxp.edit`

### For bypassing flags where you have inventory/container trust
- `gpflags.bypass.commandblacklist.inventory`
- `gpflags.bypass.commandwhitelist.inventory`
- `gpflags.bypass.noenderpearl.inventory`
- `gpflags.bypass.noelytra.inventory`
- `gpflags.bypass.nochorusfruit.inventory`
- `gpflags.bypass.noitemdrop.inventory`
- `gpflags.bypass.noitempickup.inventory` 
- `gpflags.bypass.noflight.inventory`
- `gpflags.bypass.nomcmmoskills.inventory` 
- `gpflags.bypass.nomcmmoxp.inventory`

### For bypassing flags where you have access trust
- `gpflags.bypass.commandblacklist.access`
- `gpflags.bypass.commandwhitelist.access`
- `gpflags.bypass.noenderpearl.access`
- `gpflags.bypass.noelytra.access`
- `gpflags.bypass.nochorusfruit.access`
- `gpflags.bypass.noitemdrop.access`
- `gpflags.bypass.noitempickup.access` 
- `gpflags.bypass.noflight.access`
- `gpflags.bypass.nomcmmoskills.access` 
- `gpflags.bypass.nomcmmoxp.access`