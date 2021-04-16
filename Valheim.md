## Copy save game to salt master
From the salt master
`scp steam@<valheim_server_IP>:/home/steam/.config/unity3d/IronGate/Valheim/worlds/* .`

## Update server
#### Note: Updating overwrites `start_server.sh` file, so make a backup
`/home/steam/Steam/steamcmd.sh +login anonymous +force_install_dir /home/steam/valheim +app_update 896660 validate +quit`

## Start server
```
cd /home/steam/valheim
./start_server.sh
```

## Sample start_server.sh
```
export templdpath=$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=./linux64:$LD_LIBRARY_PATH
export SteamAppId=892970


echo "Starting server PRESS CTRL-C to exit"

# Tip: Make a local copy of this script to avoid it being overwritten by steam.
# NOTE: Minimum password length is 5 characters & Password cant be in the server name.
# NOTE: You need to make sure the ports 2456-2458 is being forwarded to your server through your local router & firewall.
./valheim_server.x86_64 -name "Farms Server" -port 2456 -nographics -batchmode -world "<world_name>" -password "<password>" -public 0

export LD_LIBRARY_PATH=$templdpath
```
