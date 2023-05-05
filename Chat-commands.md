Chat commands here in BCS modded server is divided into 4 categories "cheats" , "fun" , "management" and "normalcommands". 
All categories have separate files inside [chat command folder](https://github.com/imayushsaini/Bombsquad-Ballistica-Modded-Server/tree/public-server/dist/ba_root/mods/chatHandle/ChatCommands/commands).

"cheats": contains command like /gm which likely used to do cheating and give extra powers to some player.
"fun": contains command to do fun without making it looks like biased powers to some player.
"management": contains admins/moderator commands to manage core server configuration.
"normalCommands": contains commands which can be access by anyone example /list.

Lets checkout each command in all 4 categories.

### management commands: 
* **/recents** : This command will show recent players joined to the server with there client id and account name. This will list players even if they left the server so that you can execute command on them to get more info about them or doing /ban , /mute.
* **/info** : This command will show detailed info about player, like its all linked accounts and accounts used from same IP address or same device on this server. (IP address, or device id is not always same for a player. Possible it will list some other players account too.)
* **/createteam** :  Syntax /createteam <team-name> , This will create one extra team in team mode. Use this multiple times to create infinite number of teams. (Don't use this command in FFA)
* **/hideid** : This command will hide player account info from partywindow (game roster), so that players with modded party window cant reveal any player account.
* **/showid** : This command is reverse of /hideid , if account id is currently hidden it will restore it back to normal.
* **/lm** : This command will list recent chats.
* **/gp** : syntax /gp <player index no> , use /list command to check player index numer then use /gp 4  to list global profiles registered by 4th player on server.
* **/party** : syntax /party <public/private> , example /party private , will make your party private (hide your server from public party list). /party public will make your server listed in public party list.
* **/quit** : This command will restart server.
* **/kickvote** : syntax /kickvote <enable/disable> <all/client-id> , example use /kickvote disable all , to disable kick vote completely on server. use /kickvote enable all to enable kickvote on server. User /kickvote disable 113 to disable kickvote start by 113 client-id player (he cant start kickvote now for anyone).
* **/maxplayers** : syntax /maxplayers <size of server> , example user /maxplayers 13 to change server size to 13 players.
* **/playlist** : syntax /playlist <name/code> , example use /playlist 12345 , to set 12345 playlist code for server , or use /playlist coop to change server to coop, or use /playlist smash to change player list to smash. Note: to use player list name like "smash" you need to save playlist code with this name in settings.json.


