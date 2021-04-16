## Command to destroy a Digital Ocean droplet
`salt-cloud -d -m /etc/salt/cloud.maps.d/dev-environment.map -l debug`

## Salted admin commands
### Note: Ran on the salt master, restart of server process required
#### Change max players
`salt '*' state.apply l4d2-mods.raise_max_players pillar='{"max_player_count": "<number of players>", "steamgroup": "<steamgroup #>"}'`

Eg: `salt '*' state.apply l4d2-mods.raise_max_players pillar='{"max_player_count": "7", "steamgroup": "123456789"}'`

#### Change server game mode
`salt '*' state.apply l4d2-server.server-setup pillar='{"server_mode":"<coop|versus>", "steamgroup": "<steamgroup #>"}'`

Eg: `salt '*' state.apply l4d2-server.server-setup pillar='{"server_mode":"coop"}'`

## Updating/patching app
### As steam user
> cd ~/Steam
>
> ./steamcmd.sh
>
> login anonymous
>
> force_install_dir /home/steam/L4D2
>
> app_update 222860 validate
>
> quit

## Server commands
### Type in the console where you ran the command 
`/home/steam/L4D2/srcds_run -console -game left4dead2`
* `meta list`   //list loaded mods
* `status`
* `maps *`  //list maps
* `cvarlist`  //list all commands
* `SM version` //show sourcemod version
* `sm plugins list`  //show sourcemod plugins
