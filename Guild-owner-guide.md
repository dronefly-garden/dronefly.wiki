Here are some tips for Guild owners not covered in the help:

## Global aliases

Global aliases provide `inat` and `ebird` subcommands as commands (e.g. `,taxon`, or `,t` instead of spelling out `,inat taxon`). If you are self-hosting Dronefly bot you will have to add them yourself to benefit from this convenience. On the other hand, if you have invited SyntheticBee's Dronefly bot to your guild, this is already done for you and you can skip or skim the rest of this section.

You need the core `alias` cog to be loaded to use aliases. See the Red DiscordBot documentation for help.

For a complete list of global aliases defined on iNaturalist Discord, join the guild & go to channel #bot-stuff, then use `,alias global list`. Use `,alias show` to show the definition for each alias, e.g. `,alias show taxon` should show:

> The `taxon` alias will execute the command `inat taxon`

Then define them as per:

`,alias global add taxon inat taxon` \
`,alias global add t inat taxon` \
`,alias global add sp inat taxon species`

Repeat that for each listed global alias that you want to define for your own bot instance. It's a bit tedious to define the whole set of aliases we have, but it's how it is handled for now.

## Custom commands

Many users have submitted their requests for custom commands to be added for the iNaturalist Discord guild. A custom command is something a guild owner can add themselves, i.e. it doesn't require any programming to add. Most of these are shortcuts to various web searches, usually to find more about a taxon (e.g. xeno-canto for birdsongs, shown in the example that follows). These definitions only exist on the guild where they are added, so if you want them on your guild, you'll need to define them yourself.

You need the core `customcom` cog to define and use these. Those who have invited SyntheticBee's Dronefly already have this cog loaded. See the Red DiscordBot documentation for help.

For a complete list of custom commmands defined on the iNaturalist Discord, join the guild and go to channel #bot-stuff, then use `,cc list`. Use `,cc show` to show the response for each custom command, e.g. `,cc show xc` should show a display like:

> Command: xc \
> Author: SyntheticBee \
> Created: 16/01/2020 13:47:28 \
> Type: Normal \
> Responses:
> - https://www.xeno-canto.org/explore?query={0:query}

Then define the same custom command on your guild, e.g.

`,cc add xc https://www.xeno-canto.org/explore?query={0:query}`

Repeat that for each listed custom command that you want to define on your own guild.
