## Cogs:

### inatcog

Use iNat in Discord: search for species, automatic observation preview,
compare observations/species per user & place, and more.

A selection of the principal commands are listed below. Use `[p]help iNat`
for more commands &amp; details.

#### Query Commands:

##### taxon

`[p]taxon [query]` looks up the taxon best matching the query (where `[p]` is the bot prefix). It will:

- Match the taxon with the given iNat id#.
- Match words that start with the terms typed.
- Exactly match words enclosed in double-quotes.
- Match a taxon 'in' an ancestor taxon.
- List # of observations &amp; species 'by' a user.
- List # of observations &amp; species 'from' a place.
- Filter matches by rank keywords before or after other terms.
- Match the AOU 4-letter bird code (if it's in iNat's Taxonomy).

Example `[p]taxon` queries:

```
[p]taxon bear family          -> Ursidae (Bears)
[p]taxon prunella             -> Prunella (self-heals)
[p]taxon prunella in animals  -> Prunella
[p]taxon wtsp                 -> Zonotrichia albicollis (White-throated Sparrow)
```

For each successful response, the scientific name, followed by the preferred common name (if any) is output as a link to the corresponding www.inaturalist.org taxon page, and a small thumbnail of the default image for the taxon (if any) is output beside it, similar in appearance to the following:

```
[p]taxon pare
```
<span align="top">
    <blockquote>
        <span style="float: left"><a href="https://www.inaturalist.org/taxa/9458">Myioborus pictus (Painted Redstart)</a></span>
        <img align="top" style="float: right" width="30" height="30" alt="Image of Myioborus pictus" src="https://static.inaturalist.org/photos/20389/square.jpg?1545366901"></br>
        <b style="clear: both">Matched:</b><br>
        PARE
    </blockquote>
</span>

If the matched term was neither in the scientific name, nor the preferred common name, the term that matched is shown as well.

##### map

`[p]map [taxon query 1, taxon query 2, ...]` looks up one or more taxa (see [taxon](#taxon)) and displays a link to a range map for all matching taxa. For example:

```
[p]map boreal chorus frog, spring peeper
```

<span align="top">
    <blockquote>
        <a href="https://www.inaturalist.org/taxa/map?taxa=24255,24268#4/44.15997297735885/269.0876447595656">Range map for Pseudacris maculata (Boreal Chorus Frog), Pseudacris crucifer (Spring Peeper)</a>
    </blockquote>
</span>

##### obs

`[p]obs [link|#]` looks up the observation and displays a summary. See also [Auto Commands](#auto-commands). With `autoobs` turned on (either for the channel or whole server), this command is automatically performed every time a link to the observation is mentioned by a user.

If there are sounds for the observation, the first sound will be included in the summary. On the Discord webapp or desktop client, Discord embeds a player for sounds.

##### link

`[p]link [<link>|#]` looks up an iNat link and displays a preview & summary. See also [Auto Commands](#auto-commands).

The command is subtly different from `[p]obs` in that it is intended to preview any link, including any image on the page, thereby providing a functional replacement for Discord's own automatic preview. Therefore, to suppress Discord's preview, enclose the link in angle-brackets.

To date, only observation link previews are supported. Previews for different iNat link types may be added in future releases.

```
[p]link <https://inaturalist.org/observations/2>
```

##### last

Lookup maps, taxa, or ranks for recently mentioned observations or taxa, e.g.

```
[p]last obs          -> The last observation
[p]last obs map      -> Range map for last observation
[p]last obs taxon    -> Taxon of the last observation
[p]last obs family   -> Family of the last observation
[p]last taxon order  -> The order of the last taxon
```

#### Auto Commands:

##### inat show autoobs

`[p]inat show autoobs`

Shows the automatic observation summary settings for the server & channel. Example output:

```
Dronefly: Server observation auto-preview is on.
Dronefly: Channel observation auto-preview is inherited from server (on).
```

##### inat set autoobs server

`[p]inat set autoobs server [on|off]`

Turn on or off automatic summaries of observation links mentioned in any channel on the server. **Requires Admin or Manage Messages permission**.

##### inat set autoobs

`[p]inat set autoobs [on|off|inherit]`

Turn on, off, or inherit from the `autoobs server` setting automatic summaries of observation links pasted to the current channel. **Requires Admin or Manage Messages permission**.

The default is `[p]inat set autoobs inherit`. Specify `on` or `off` to override the server setting per channel.

#### User commands:

##### user add

```
[p]user add [discord-user] [inat-user]
```

Add the Discord user with the specified iNat user id#, login, or profile link to the User config store. **Requires Admin or Manage Roles permission.**

*Note: discord-user is used here, not discord-member to improve comprehension of guild channel history & contributions from those users emeritus on the iNat platform.*

##### user remove

```
[p]user remove [discord-user]
```

Remove the user from the User config store. **Requires Admin or Manage Roles permission.**

##### user

```
[p]user [discord-user]
```

Show the user if present in the User config store.

### ebirdcog

Provides commands to access the eBird platform. *Note: you must apply for an eBird API key to use this cog.*

**As of Nov 11, 2026, all outstanding `ebirdcog` issues have been closed. This cog has been unmaintained for years and there are no plans to revive it. The current feature set is provided as-is and will receive fixes on a "best effort" basis, but otherwise no new features are planned for this cog.**

#### Commands:

The following commands are supported (where `[p]` is the bot prefix).

```
[p]ebird checkdays            Checks days setting.
[p]ebird checkregion          Checks region setting.
[p]ebird hybrids              Reports recent hybrid observations.
[p]ebird setdays              Sets days considered recent (1 through 30; default: 30).
[p]ebird setregion            Sets region (default: CA-NS; e.g. US-MA, etc.).
```

