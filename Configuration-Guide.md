#Site Configuration Guide

To start off please configure the services you would like to use.
first run main2.py at least once to generate all the configs

## Discord
to enable discord first set the "Enabled" variable to `true` 

please get a bot api token from https://discordapp.com/developers/applications
then place the api token into `.\config\auth\discord.json` under the `Token` key


## Youtube

to enable youtube first set the "Enabled" variable to `true` 

Then make sure the files `client_secrets.json` and the `oauth.json` are in the `.\config\auth` folder.

To get the auth files

Step 1) go to the google developer dashboard https://console.developers.google.com/apis/dashboard 

Step 2) go to library and find youtube data api v3 and enable it

Step 3) go to the credientials page and hide credientials.

Step 4) select oauth client id and set the application type to other

Step 5) give it a name

step 6) download the client secrets and copy the client_secrets.json oauth to the folder `.\config\auth`

Step 7) start the bot and create the oauth.json by following the webpage



## IRC

for irc you must enable all the things u want running.

