# Modpacks Overview

By default, it seems that there is not any easy way to manage modpacks.
The forums have a section for people to share them, but mostly its people sharing links to cloud hosted archives that contain the actual modpacks.
This, to me, is not an ideal way to handle modpacks. 

Rustique takes a different approach and gives you full control over managing your modpacks. 
You can even use multiple mod packs at once! Of course you'll want to make sure the mods don't overlap or you might end up with a broken world. 
The point is, you CAN do that. And the best part, you can ENABLE these modpacks WITHOUT clobbering your existing mods. 

### How does this work?
Ok now for the meat and potatoes, as they say.

Rustique piggybacks off the existing mod system. 
Each mod for VS has to have its own `modinfo.json` for it to be a valid mod and modpacks are just mods that don't do anything EXCEPT for a list of dependencies (which is in the modinfo.json).
With `Rustique modpack install modpack-id`, you download this "mod" (the modpack) and rustique resolves the dependencies and downloads them into a folder designated for that modpack. 

Once you have a modpack installed, you simply run `Rustique modpack enable modpack-id` and rustique will create symlinks from that newly created folder to your existing mods directory. 
Thats it! Once you run the game you'll see all the mods you've enabled. The advantage here is that you can switch between modpacks or even mix-n-match packs, all without actually modifying your mods directory. 


Ok, that was a lot of words and it was probably poorly explained, my bad.. Lets go through an example from start to finish, so you can see how to install and enable a modpack for the first time.


### Where do you get modpacks?
Before we jump into installing, you might be wondering where you can even find modpacks. The modDB doesn't have anything that lets you find mods packs specifically.
The forums does have a section for modpacks, but mostly these are files hosted on things like dropbox or google drive containing all the mods already. Rustique **DOES NOT** work with those.

Rustique is entirely designed to work from the modsDB. 
Any modpack created with `Rustique modpack create` will be compatible, obviously, and any pack that is created where the mods are listed in the `dependencies` section of the `modinfo.json` file will work. (thats literally what rustique does when it creates one)

Rustique is still new, so there may not be many modpacks that will be compatible, but hope that will change in the future. For now, you'll have to check the mods DB download files to see how they are setup.
Hopefully any pack created with rustique, the author will mention its compatible.


Ok, on to the actual example


### Example of Installation
I'm going to walk through using `Rustique` to locate a modpack and install it, all without every having to leave your terminal or visiting the modDB website. 

I found 1 modpack on the site that I know works, so I'll use that in this example. I have not actually played the modpack, this is just a demonstration.


1. Locate a modpack with `Rustique search`
```shell
$ ./Rustique search -q modpack
```
The `-q` stands for query and will search all text fields from the following api call: https://mods.vintagestory.at/api/mods 

##### This is the results of that command. In the terminal its all nicely colored :3

```markdown
╭───────┬──────────────────────────────────────────┬──────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ ModID ┆ Name                                     ┆ Summary                                                                                              │
╞═══════╪══════════════════════════════════════════╪══════════════════════════════════════════════════════════════════════════════════════════════════════╡
│  4124 ┆ Theysa Test Mod Pack                     ┆ This is a test for Rustique modpack. this is not a real modpack!                                     │
│>>3908 ┆ Temporal Magic Machine Village           ┆ Modpack loader for some nice mods.                                                                   │
│  3650 ┆ Comunidad Palangana MP                   ┆ Comunidad Palangana Modpack                                                                          │
│  3124 ┆ Goldfish Games Modpack                   ┆ This is a modpack for those participating in the Goldfish Games server.                              │
│  2831 ┆ Modpack for Skyblock server              ┆ Modpack for public Multiplayer Skyblock Economy server. -->> www.vintagestory.cz/skyblock            │
│  2613 ┆ Mod Packer                               ┆ A tool to help create and download mod packs.                                                        │
│  2380 ┆ Rhyno's Modpack - Fields of Gold Patched ┆ A version of Fields of Gold by Vinter_Nacht which patches the thatch roof recipes.                   │
│  2027 ┆ The Resurgence Pack                      ┆ A modpack containing the changes used on the Resurgence RP server                                    │
│  1667 ┆ Nyrland Misc Mod                         ┆ Modpack specifically for the Nyrland RP server, won't be of any use to anyone else outside of it.    │
│  1471 ┆ Vintage Story Mod Pack Launcher          ┆ Multiple Mod Pack Manager with Instanced Data Folders specific to each Mod Pack                      │
│  1447 ┆ Conquest Nature Pack [pre-Alpha]         ┆ A complete world gen overhaul for Vintage Story and future add-on for the Conquest Reforged modpack. │
│  1199 ┆ DarkPlayground Server Mod                ┆ Server Modpack                                                                                       │
╰───────┴──────────────────────────────────────────┴──────────────────────────────────────────────────────────────────────────────────────────────────────╯
```

I marked the modpack we are interested in, `Temporal Magic Machine Village`. (You won't see the **>>** in the terminal)
As you can see we get the ModID, name and a description about our search results. The ModID is what we need.

To learn more about search use command: `Rustique help search`

Lets get some more info about this modpack using its ID ***3908***

```shell
$ ./Rustique info 3908
```
```markdown
╭───────────┬─────────────────────────────────────────────╮
│ 3908      ┆        Temporal Magic Machine Village       │
╞═══════════╪═════════════════════════════════════════════╡
│ Author    ┆ Snossoz                                     │
│ URL       ┆ https://mods.vintagestory.at/show/mod/23104 │
│ Side      ┆ both                                        │
│ Tags      ┆ Cheat, Other                                │
│ Downloads ┆ 294                                         │
│ Follows   ┆ 16                                          │
│ Comments  ┆ 1                                           │
╰───────────┴─────────────────────────────────────────────╯
╭─────────┬────────────────────────┬─────────────────────────────────────────────────────────╮
│ Version ┆ Game Versions          ┆                        Changelog                        │
╞═════════╪════════════════════════╪═════════════════════════════════════════════════════════╡
│ 1.1.4   ┆ v1.20.11-rc.1,v1.20.10 ┆ Just an update                                          │
│         ┆                        ┆                                                         │
│ 1.1.3   ┆ v1.20.11-rc.1,v1.20.10 ┆ * Huge Update                                           │
│         ┆                        ┆ * Removed Natural Spawns (no longer compatible with VS) │
│         ┆                        ┆                                                         │
│ 1.1.2   ┆ v1.20.9                ┆ Just an update                                          │
│         ┆                        ┆                                                         │
╰─────────┴────────────────────────┴─────────────────────────────────────────────────────────╯
╭────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
  By default, this list is limited to 3 versions. To see all versions, use [-v 0]. To see an arbitrary number of versions n, use [-v n].  
╰────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
```

Info shows us some more information, specifically versions, compatible game versions and a changelog. 
If you run pass `-d` to the info command, you will also see the full description as you would on the modDB site. See `Rustique help info`

Ok, so we can see that the latest version `1.1.4` is compatible with the latest version as of writing this. 

Great, now we can install this modpack, again with its ModID of `3908` 

*(There is also a text modid, which we'll discover later thats easier to remember, the numerical is all that is available to us at this point)*

```shell
$ ./Rustique modpack install 
```
```markdown
╭─────────────────────────────╮
  Downloading Modpack 3908...  
╰─────────────────────────────╯
 ╭───────────────────────────────────────────────────────────╮
1)  Syncing...   /home/.../.config/rustique/modpacks/packs  
 ╰───────────────────────────────────────────────────────────╯
╭────────────────────────────────────╮
  Sync operation completed:    1.08s  
╰────────────────────────────────────╯
 ╭─────────────────────────────────────────────────────────────────────╮
2)  Syncing...   /home/.../.config/rustique/modpacks/installed/tmmv  
 ╰─────────────────────────────────────────────────────────────────────╯
╭────────────────────────────────────╮
  Sync operation completed:    1.80s  
╰────────────────────────────────────╯
╭──────────────────────────────────────────────────────────────────╮
│ Successfully installed Modpack:   Temporal Magic Machine Village │
╰──────────────────────────────────────────────────────────────────╯
╭───────────────────────────────────────────────╮
  Modpack Install operation completed:    6.36s   
╰───────────────────────────────────────────────╯
```

Its a bit noisy.. The important thing is that is completed! 

I marked the two sync commands to point out the locations.

1) Modpacks themselves are downloaded to `~/.config/rustique/modpacks/packs` on Linux/Mac and `%appdata%/rustique/modpacks/packs` on Windows. 
This is the actual .zip that contains the information about what mods are in this modpack. 
2) The mods for the modpacks are downloaded to `~/.config/rustique/modpacks/installed/mod-id` on Linux/Mac and `%appdata%/rustique/modpacks/installed/mod-id` on Windows. 
The **mod-id** will be the text form of the ModID *IF* it's available. Because a lot of authors don't read the modinfo.json spec carefully, you may see the numerical version here, they work the same.


Now that we have a modpack installed successfully, lets `list` our installed modpacks to get some more info. (Mainly the modid)

```shell
$ ./Rustique modpack list
```
```markdown
╭────────────────────────────────┬───────┬─────────┬────────────────┬────────────────────────────────────────────┬────────────────────────────────────────────╮
│ Name                           ┆ ModID ┆ Version ┆ Latest Version ┆ Dependencies                               ┆ Description                                │
╞════════════════════════════════╪═══════╪═════════╪════════════════╪════════════════════════════════════════════╪════════════════════════════════════════════╡
│ Temporal Magic Machine Village ┆ tmmv  ┆   1.1.4 ┆          1.1.4 ┆ [ancienttools@1.5.25], [angelbelt@1.6.0]   ┆ Modpack loader for some nice mods. Core    │
│                                ┆       ┆         ┆                ┆  [animalcages@3.2.2]                       ┆ features are: new technology after the     │
│                                ┆       ┆         ┆                ┆  [axleinblocks@1.20.1-rc.5]                ┆ steel age, magic, automation and concrete  │
│                                ┆       ┆         ┆                ┆  [butchering@1.8.2], [carryon@1.8.0]       ┆ as well as the ability to find and found   │
│                                ┆       ┆         ┆                ┆  [cats@3.2.0], [chiseltools@1.14.17]       ┆ villages!                                  │
│                                ┆       ┆         ┆                ┆  [continentalworld@1.1.0]                  ┆                                            │
│                                ┆       ┆         ┆                ┆  [craftablejparts@1.0.0]                   ┆                                            │
│                                ┆       ┆         ┆                ┆  [decoclock@0.10.1], [decor@1.3.0]         ┆                                            │
│                                                                           ..........
│                                ┆       ┆         ┆                ┆  [xskills@0.8.19]                          ┆                                            │
╰────────────────────────────────┴───────┴─────────┴────────────────┴────────────────────────────────────────────┴────────────────────────────────────────────╯
```
*I truncated the output because there are a lot of mods so the table was huge.* 


This command shows what modpacks are installed, their version, and dependencies (the mods in the modpack). 
This is identical to the `Rustique list` command except you won't see a `Missing Dependencies` column. 

Finally, lets enable modpack! Here we will use the modid `tmmv`. The enable command will only use the modid that shows up in `list`. If you see a numerical ID where it says `tmmv`, then use the numerical id

_<u>`!NOTE FOR WINDOWS!: You have to run powershell, or whatever terminal you are using, as administrator. Symlinks can only be created by an admin for some reason.`</u>_


```shell
$ ./Rustique modpack enable tmmv
```
```markdown
╭───────────────────────────────────╮
  Modpack: [tmmv] has been enabled!  
╰───────────────────────────────────╯
```

And that's it! The `Temporal Magic Machine Village` modpack is now enabled! Load up the game and check out the mods to see them all in there! 

As I mentioned further up the page, these mods get symlinked to your default mods directory which is `~/.config/VintagestoryData/Mods` on Unix, and `%appdata%/Vintagestory/Mods` on Windows.
A symlink is shorthand for symbolic link. Basically, a shortcut to the location of the actual mod zip. 
This is what allows Rustique to manager multiple modpacks at once, without having to manually move things around.

You can see these symlinks (at least on linux/mac) with the following command
```shell
$ ls -alh ~/.config/VintagestoryData/Mods
```

Now you can load up the game and play as if you installed all those mods yourself. Rustique takes care of all the heavy lifting so you can spend more time playing and less time managing mods.


If you decide you want to disable that modpack, just use the disable command and all the symlinks gets removed for ONLY the modpack you tell it. 
This way if you have multiple modpacks, you won't disable all of them

```shell
$ ./Rustique modpack disable tmmv
```
```markdown
╭────────────────────────────────────╮
  Modpack: [tmmv] has been disabled!  
╰────────────────────────────────────╯
```

## Create

## Install

## List

## Update 

## Enable/Disable

## Info