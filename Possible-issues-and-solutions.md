Q. No one can connect to the server, server console shows every disconnect right after attempting to connect. May have a client side message about ‘enforcing file validation’, or something.

A. Try running the [Updating/patching app section](https://github.com/Farm8763/salty_l4d2_server/wiki/Administration-Stuff#updatingpatching-app) to see if there is a server update. Clients also need to be workshop subscribed to the same custom game maps as the server is hosting.

Q. How to change the number of players (eg. 6v6 or 6 player coop)

A. See [salty_l4d2_server#change-max-players](https://github.com/Farm8763/salty_l4d2_server#change-max-players)

Q. I don’t see the server in the ‘steam group servers’ list on the L4D2 main screen

A. Couple possible issues
* sv_cheats set to 1 in server.cfg, should be 0, I believe that having cheats on breaks the Steam Groups
* Check for errors in the server console
* You aren’t in the Steam Group/steam group or the value in server.cfg is wrong. Did you overwrite your steamgroup with the default value in the config?
