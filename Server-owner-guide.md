Here are some tips for Server owners not covered in the help:

## Custom commands

Many users have submitted their requests for custom commands to be added for the iNaturalist Discord server. A custom command is something a server owner can add themselves, i.e. it doesn't require any programming to add. Most of these are shortcuts to various web searches, usually to find more about a taxon (e.g. xeno-canto for birdsongs, shown in the example that follows). These definitions only exist on the server where they are added, so if you want them on your server, you'll need to define them yourself.

You need the core `customcom` cog to define and use these. Those who have invited SyntheticBee's Dronefly already have this cog loaded. See the Red DiscordBot documentation for help.

For a complete list of custom commmands defined on the iNaturalist Discord, join the server and go to channel #bot-stuff, then use `,cc list`. Use `,cc show` to show the response for each custom command, e.g. `,cc show xc` should show a display like:

> Command: xc \
> Author: SyntheticBee \
> Created: 16/01/2020 13:47:28 \
> Type: Normal \
> Responses:
> - https://www.xeno-canto.org/explore?query={0:query}

Then define the same custom command on your server, e.g.

`,cc add xc https://www.xeno-canto.org/explore?query={0:query}`

Repeat that for each listed custom command that you want to define on your own server.
