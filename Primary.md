# Primary Commands

These commands are the core of Rustique and the primary ones you will use day-to-day.


## Sync

---
**Usage: Rustique sync [OPTIONS]**

---

Sync is the underlying function that Rustique uses for everything. It creates a file called `rustique-sync.json` in your mods folder and holds information about all your mods. This is essentially a database, but simpler and human-readable. I had considered using a sqlite db, but I felt it's important to see what Rustique was doing.

Since the sync file is treated as the source of truth for Rustique there are a few commands that run sync automatically if it detects there is no valid `rustique-sync.json` file; such as [List](#list) and [Update](#update). 

Sync is pretty simple and only have a few flags.

### Sync Flags
* `-s, --sync-search-db`
  * While not actually a database, just another json file. This sync command saves a local copy of the api call `https://mods.vintagestory.at/api/mods` that hase some information about every mod on the mod site. 
  * The file saved is about **~2mb**. 
  Rustique uses this for its search functionality as I found the api search to be terrible. Using this also speeds up searching significantly as the only API call is the initial one to save the file. 
  * Rustique runs this automatically `once a day`. 
* `-g, --sync-game-versions`
  * Rustique saves a local copy of `https://mods.vintagestory.at/api/gameversions/` as well. 
  * This contains the valid game versions for Vintage Story and is used to verify game versions are correct for the [Download](utility#download) command and for version pinning.
  * Rustique runs this automatically `once a day`.

### Examples

Sync is the first command you run before you an update your mods. It also provides extra information to the [List](#list) command.

```shell
$ Rustique sync
```
```markdown
╭───────────────────────────────────────────────────────╮
  Syncing...   /home/..../.config/VintagestoryData/Mods  
╰───────────────────────────────────────────────────────╯
╭────────────────────────────────────╮
  Sync operation completed:    1.44s  
╰────────────────────────────────────╯
```
  
Pretty straight forward. You run this command, then proceed to use list, update, delete to actually manage your mods. 

### Where is the sync file saved?
The sync file is saved to any directory you tell Rustique to look at for mods.

#### Default locations
These locations are the recommended default location for mods. There are technically 2 mods folders by default, one in the Vintage Story binary directory and the ones I outline below. It's recommended to use the locations below and NOT the mod folder thats next to the VS binary.

* **Linux & Mac**
  * `~/.config/VintagestoryData/Mods`
* **Windows**
  * `%appdata%/Vintagestory/Mods`

When you run sync, a `rustique-sync.json` file will be created at one of those locations. However, you change the default mod location via the [Config](config) settings.

If you have mods in a different location, you can point Rustique to that folder manually OR update the [Configs](config) default location.

**I used a location from a [modpack](modpacks) that is installed**

```shell
$ Rustique -m ~/.config/rustique/modpacks/installed/tmmv sync
```
```markdown
╭──────────────────────────────────────────────────────────────────╮
  Syncing...    /home/.../.config/rustique/modpacks/installed/tmmv  
╰──────────────────────────────────────────────────────────────────╯
╭────────────────────────────────────╮
  Sync operation completed:    2.29s  
╰────────────────────────────────────╯
```
Because we passed `-m /path/to/mods` a sync file will now be saved at that location containing all the info about the mods in that folder only.

## Update

---
**Usage: Rustique update [OPTIONS] [MOD_IDS]...**

---

**<p style="color: orange">Important Make sure to run [Sync](#sync) first or there will be nothing to update.</p>**

Update is exactly what it sounds like, it updates your mods. You can update mods individually or all at once.

### Flags
* `-a, --all`
  * Used to update all mods installed, if any. This works even if there is only 1 mod that needs updating.
* `-k, --keep-old-files`
  * By default, Rustique will delete the old mod file after updating. UNLESS the files are the same name. 
  * Setting this flag will tell Rustique to leave the old file in place. IMO it's better to just make sure backups are enabled instead of using this flag. Rustique doesn't really manage multiple of the same mods well, it always grabs the newest version as priority.
  * I mainly use this for testing, but its available if you have a need.

### Update all mods
```shell
$ Rustique update -a
```
```markdown
╭──────────────────╮
  Updating mods...  
╰──────────────────╯
╭──────────────────────────┬────────╮
│  Successfully Installed  ┆        │
╞══════════════════════════╪════════╡
│ Alchemy                  ┆ 1.6.50 │
│ Combat Overhaul : Armory ┆ 0.2.4  │
╰──────────────────────────┴────────╯
╭──────────────────────────╮
│ Total mods Installed   2 │
╰──────────────────────────╯
╭──────────────────────────────────────╮
  Update operation completed:    0.50s  
╰──────────────────────────────────────╯
╭──────────────────────────────────────────────────────╮
  Syncing...   /home/.../.config/VintagestoryData/Mods  
╰──────────────────────────────────────────────────────╯
╭────────────────────────────────────╮
  Sync operation completed:    1.46s  
╰────────────────────────────────────╯

```
In this example both `Alchemy` & `Combat Overhaul : Armory` were updated. Rustique will everything that needs it.


### Update specific mods
Lets say you ONLY wanted to update the `Alchemy` mod. 

```shell
$ Rustique update alchemy
```
```markdown
╭──────────────────╮
  Updating mods...  
╰──────────────────╯
╭────────────────────────┬────────╮
│ Successfully Installed ┆        │
╞════════════════════════╪════════╡
│ Alchemy                ┆ 1.6.50 │
╰────────────────────────┴────────╯
╭──────────────────────────╮
│ Total mods Installed   1 │
╰──────────────────────────╯
╭──────────────────────────────────────╮
  Update operation completed:    0.49s  
╰──────────────────────────────────────╯
╭──────────────────────────────────────────────────────╮
  Syncing...   /home/.../.config/VintagestoryData/Mods  
╰──────────────────────────────────────────────────────╯
╭────────────────────────────────────╮
  Sync operation completed:    1.51s  
╰────────────────────────────────────╯
```
Even though I have the `armory` mod installed, rustique only updated `alchemy`. Super simple!

## List

---
Usage: Rustique list [OPTIONS]

---

Running [Sync](#sync) first is a good idea to get the most accurate info. If there is no sync file present, sync will run first automatically.


### Flags
* `-u, --updates`
  * Shows only mods that have updates available.
* `-g, --game-versions <MAJOR.MINOR>`
  * This flag shows all the valid VS game versions. This is most useful when using the [Download](utility#download) command or for pinning game versions.
  * Example: -g 1.20 - This will show all valid game versions for 1.20.X.
* `-e, --export-as <TYPE>`
  * Export to a different format. Right now only `csv` is a valid choice. More may be added in the future
* `-c, --columns <COLUMNS>`
  * --columns overrides the listed columns shown with the values you pass here
  * Valid columns: `[name, mod-id, version, latest-version, deps, missing-deps, changelog, description, website, game-version, last-update-local, last-update-remote, pinned-version, has-backup, filename, mod-url]`
  * **NOTE:**  If you choose to display the changelog AND export as csv, the changelog column may get truncated due extra long values. Save the output to a file if you need to save the results with changelog with `-f /path/to/file`
* `-f, --file-path`
  * Save the output of list to a file. This may be required if you are displaying the changelog and want to export as CSV.
  * **REQUIRES** `-e csv` for now. 
  
  

List is one of the more simple commands. It'll show you some info about all the mods you have installed. The table columns can be configured
 in [Config](config#table).

Normal usage
### Normal usage
```shell
$ Rustique list
```
```markdown
╭──────────────────────────┬────────────────┬─────────┬────────────────┬────────────────────┬──────────────────────┬────────────────────────────────────────────────────────────────╮
│ Name                     ┆ ModID          ┆ Version ┆ Latest Version ┆ Dependencies       ┆ Missing Dependencies ┆ Description                                                    │
╞══════════════════════════╪════════════════╪═════════╪════════════════╪════════════════════╪══════════════════════╪════════════════════════════════════════════════════════════════╡
│ Alchemy                  ┆ alchemy        ┆  1.6.50 ┆         1.6.50 ┆                    ┆                      ┆ An alchemy mod that adds a couple of player enhancing potions. │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ Combat Overhaul          ┆ combatoverhaul ┆   0.3.9 ┆          0.3.9 ┆ [overhaullib@*]    ┆                      ┆                                                                │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ Combat Overhaul : Armory ┆ armory         ┆   0.2.3 ┆          0.2.4 ┆ [combatoverhaul@*] ┆                      ┆ Weapons, shields and armor                                     │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ Overhaul Library         ┆ overhaullib    ┆   0.2.8 ┆          0.2.8 ┆                    ┆                      ┆                                                                │
╰──────────────────────────┴────────────────┴─────────┴────────────────┴────────────────────┴──────────────────────┴────────────────────────────────────────────────────────────────╯
```

As you can see there a good bit of information here. And if you notice, one mod is out of date. (in the terminal you will see pretty colors :3)


Lets list only by mods that need updating. 

#### Show only updates
```shell
$ Rustique list -u
```
```markdown
╭──────────────────────────┬────────┬─────────┬────────────────┬────────────────────┬──────────────────────┬────────────────────────────╮
│ Name                     ┆ ModID  ┆ Version ┆ Latest Version ┆ Dependencies       ┆ Missing Dependencies ┆ Description                │
╞══════════════════════════╪════════╪═════════╪════════════════╪════════════════════╪══════════════════════╪════════════════════════════╡
│ Combat Overhaul : Armory ┆ armory ┆   0.2.3 ┆          0.2.4 ┆ [combatoverhaul@*] ┆                      ┆ Weapons, shields and armor │
╰──────────────────────────┴────────┴─────────┴────────────────┴────────────────────┴──────────────────────┴────────────────────────────╯
```

And there you go! `list -u` really shines when you have lots of mods and only care about what needs to update.

#### List game versions
This command will show all valid game versions for the major.minor that you provide. You can also show everything by passing `-g 1` which will show all game versions in 1.X.X.

Version pinning and the [Download](utility#download) commands use game version numbers.

```shell
$ Rustique list -g 1.20
```
```markdown
╭────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
   [1.20.11], [1.20.11-rc.1], [1.20.10], [1.20.9], [1.20.8], [1.20.8-rc.2], [1.20.8-rc.1], [1.20.7], [1.20.6], [1.20.5], [1.20.5-rc.3], [1.20.5-rc.2], [1.20.5-rc.1], [1.20.4],   
  [1.20.4-rc.4], [1.20.4-rc.3], [1.20.4-rc.2], [1.20.4-rc.1], [1.20.3], [1.20.2], [1.20.1], [1.20.0], [1.20.0-rc.9], [1.20.0-rc.8], [1.20.0-rc.7], [1.20.0-rc.6], [1.20.0-rc.5],  
                                                    [1.20.0-rc.4], [1.20.0-rc.3], [1.20.0-rc.2], [1.20.0-rc.1], [1.20.0-pre.0]                                                    
╰────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
```

## Install

---
Usage: Rustique install [OPTIONS] [MOD_IDS]...

---

Install lets you, well, install new mods. You need either the numerical ModID or the text ModID to download a new mod. These can be discovered by searching with `Rustique search -q 'name of mod'`. See [Searching](utility#search).

Any mod installed this way will also take care of its dependencies. If the dependencies are already installed, then it just downloads the mod itself

So you found your modid, you know its `armor` so lets download the latest version. Armor has a few dependencies, so we can see how that is handled.

### Install with dependencies
```shell
$ Rustique install armor
```
```markdown
╭───────────────────────╮
  Installing..   armory  
╰───────────────────────╯
╭─────────────────────────┬───────╮
│  Successfully Installed ┆       │
╞═════════════════════════╪═══════╡
│ Combat Overhaul         ┆ 0.3.9 │
│ Combat Overhaul: Armory ┆ 0.2.4 │
│ Overhaul lib            ┆ 0.2.8 │
╰─────────────────────────┴───────╯
╭──────────────────────────╮
│ Total mods Installed   3 │
╰──────────────────────────╯
╭───────────────────────────────────────────────────────╮
  Syncing...   /home/..../.config/VintagestoryData/Mods  
╰───────────────────────────────────────────────────────╯
╭────────────────────────────────────╮
  Sync operation completed:    1.46s  
╰────────────────────────────────────╯
╭───────────────────────────────────────╮
  Install operation completed:    4.58s  
╰───────────────────────────────────────╯
```

Install found Armory and pulled in its dependencies; combat overhaul which has overhaul lib as its dependency. You can use [List](#list) again to see all the dependencies for these mods.
It handles dependency chains without any issue!

### Install a specific version

Maybe you have a specific version you want to install. Maybe the latest version has bugs and you don't want to deal with that. 
You can use [Info](utility#info) to find versions for this mod that are valid. We'll use armory again here.

To install a specific version you can use `modid@version` instead of just `modid`

Lets find the version we want
```shell
$ Rustique info armory
```
```markdown
╭───────────┬─────────────────────────────────────────────╮
│ 2651      ┆           Combat Overhaul: Armory           │
╞═══════════╪═════════════════════════════════════════════╡
│ Author    ┆ Maltiez                                     │
│ URL       ┆ https://mods.vintagestory.at/show/mod/15285 │
│ Side      ┆ both                                        │
│ Tags      ┆ Weapons                                     │
│ Downloads ┆ 119834                                      │
│ Follows   ┆ 1030                                        │
│ Comments  ┆ 137                                         │
╰───────────┴─────────────────────────────────────────────╯
╭─────────┬───────────────┬──────────────────────────────────────────────────────────────────────────────╮
│ Version ┆ Game Versions ┆                                   Changelog                                  │
╞═════════╪═══════════════╪══════════════════════════════════════════════════════════════════════════════╡
│ 0.2.4   ┆ 1.20.7        ┆ Fixed sabre recipe                                                           │
│         ┆               ┆                                                                              │
│         ┆               ┆ Added french translation by Kyane                                            │
│         ┆               ┆                                                                              │
│ 0.2.3   ┆ 1.20.7        ┆ Changed long-axe smithing recipe                                             │
│         ┆               ┆                                                                              │
│ 0.2.2   ┆ 1.20.7        ┆ Added sabres that deal more damage then 1h swords, but has lower damage tier │
│         ┆               ┆                                                                              │
╰─────────┴───────────────┴──────────────────────────────────────────────────────────────────────────────╯
```
From this list, we wanted to grab the version before the latest, `0.2.3`. Lets install that.

```shell
$ Rustique install armory@0.2.3
```
```markdown
╭─────────────────────────────╮
  Installing..   armory@0.2.3  
╰─────────────────────────────╯
╭─────────────────────────┬───────╮
│  Successfully Installed ┆       │
╞═════════════════════════╪═══════╡
│ Combat Overhaul         ┆ 0.3.9 │
│ Combat Overhaul: Armory ┆ 0.2.3 │
│ Overhaul lib            ┆ 0.2.8 │
╰─────────────────────────┴───────╯
╭──────────────────────────╮
│ Total mods Installed   3 │
╰──────────────────────────╯
╭───────────────────────────────────────────────────────╮
  Syncing...   /home/..../.config/VintagestoryData/Mods  
╰───────────────────────────────────────────────────────╯
╭────────────────────────────────────╮
  Sync operation completed:    1.47s  
╰────────────────────────────────────╯
╭───────────────────────────────────────╮
  Install operation completed:    4.48s  
╰───────────────────────────────────────╯
```

And just like that you have a specific version installed! Now, if you run sync + update, it will update this version to the latest. 
Dependency versions are taken directly out of the modinfo.json file that comes with the mod you installed. So if `armory` needs `combat overhaul 0.2.8`, then `0.2.8` will be installed.


### Install Missing Dependencies
Using Rustique to download your mods will always take care of dependencies automatically. BUT if you install mods in a different way, you may not have them. 
Let's use list to see a mod does not have its dependencies installed already.

NOTE: If you install mods outside rustique, you will need to run [Sync](#sync) manually to obtain info about it, otherwise rustique won't know anything about that mod.

```shell
$ Rustique list
```
```markdown
╭────────────────────────────┬────────────────────┬─────────┬────────────────┬────────────────────────────┬────────────────────────────┬───────────────────────────────────────────────────╮
│ Name                       ┆ ModID              ┆ Version ┆ Latest Version ┆ Dependencies               ┆ Missing Dependencies       ┆ Description                                       │
╞════════════════════════════╪════════════════════╪═════════╪════════════════╪════════════════════════════╪════════════════════════════╪═══════════════════════════════════════════════════╡
│ The Working Classes Combat ┆ twccormcompatredux ┆   1.0.0 ┆          1.0.1 ┆ [combatoverhaul@0.1.25]    ┆ [combatoverhaul@0.1.25]    ┆ The mod makes the 3 mods mentioned compatable. It │
│ Overhaul Rustbound Magic   ┆                    ┆         ┆                ┆  [rustboundmagic@2.1.48]   ┆  [rustboundmagic@2.1.48]   ┆ is only needed if you intend to use all three.    │
│ Compatability              ┆                    ┆         ┆                ┆  [theworkingclasses@1.0.3] ┆  [theworkingclasses@1.0.3] ┆                                                   │
╰────────────────────────────┴────────────────────┴─────────┴────────────────┴────────────────────────────┴────────────────────────────┴───────────────────────────────────────────────────╯
```

So we installed this mod and didn't grab its dependencies, as you can see it has a few of them. Luckily Rustique can install specifically missing dependencies to ease the pain! There are actually a lot of mods where the author doesn't explicitly mention what dependencies they have and is one reason Rustique was created in the first place.

```shell
$ Rustique install -m
```
```markdown
╭────────────────────────┬───────╮
│ Successfully Installed ┆       │
╞════════════════════════╪═══════╡
│ Combat Overhaul        ┆ 0.3.9 │
│ Expanded Matter        ┆ 3.2.2 │
│ Overhaul lib           ┆ 0.2.8 │
│ Rustbound Magic        ┆ 2.5.6 │
│ The Working Classes    ┆ 1.0.4 │
│ Trait Acquirer         ┆ 0.9.6 │
╰────────────────────────┴───────╯
╭──────────────────────────╮
│ Total mods Installed   6 │
╰──────────────────────────╯
╭───────────────────────────────────────────────────────╮
  Syncing...   /home/..../.config/VintagestoryData/Mods  
╰───────────────────────────────────────────────────────╯
╭────────────────────────────────────╮
  Sync operation completed:    1.85s  
╰────────────────────────────────────╯
╭───────────────────────────────────────╮
  Install operation completed:    5.47s  
╰───────────────────────────────────────╯
```

Wow! There are even more mods here than we thought! Thats because some of the dependencies of `twccormcompatredux` also have dependencies of their own, instead of just the 3 we saw with list, 6 were installed.
All without having to track down all the dependencies on your own! Pretty nice, right?

## Delete

---
Usage: Rustique delete [OPTIONS] 

---

Delete does what it says, deletes mods. You MUST provide `[-m, --mod-id]` OR `[-a, --all]`.
There is not much nuance to this command, you use it to delete things.


**CAUTION:** There is NO confirmation with delete. Be sure what you are deleting is what you want to delete.
Of course, you can easily reinstall if you need.

### Flags

* `-m, --mod-id ...`
  * Specify the mod(s) you would like to delete. You use a list here. Example: `Rustique delete -m alchemy armory`
  * You can specify a specific version with the following: `-m modid@version`, EXAMPLE: `-m alchemy@1.6.49`
  * **REQUIRED:** This field is required, unless you use `-a, --all`. 
* `-b, --mod-backups`
  * Used with `-m, --mod-id` to delete the backups of the mod specified
  * Mod backups only happen if you have them enabled in the config. See [Config](config#backups)
* `-a, --all <TYPE>`
  * Specifying -a will allow you to delete ALL of the particular type.
  * If **TYPE** is `mods`, then ALL mods in your mod dir will be deleted, EXCEPT for any modpack mods. 
  * If **TYPE** is `backups`, then ALL mods that have been backup will be deleted. 
  * If **TYPE** is `both`, then ALL mods AND backups will be deleted, EXCEPT for modpack mods. The backups for modpack mods are in the same location as any other backup, so those would be removed.
  * Valid TYPE: `[mods, backups, both]`


### How to use
Delete is pretty straight forward. Call `delete` with `-m modid`  and it will remove. 

#### Example
For this example we have the following mods installed.

```markdown
╭──────────────────────────┬────────────────┬─────────╮
│ Name                     ┆ ModID          ┆ Version │
╞══════════════════════════╪════════════════╪═════════╡
│ Alchemy                  ┆ alchemy        ┆  1.6.49 │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌┤
│ Alchemy                  ┆ alchemy        ┆  1.6.50 │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌┤
│ Combat Overhaul          ┆ combatoverhaul ┆   0.3.9 │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌┤
│ Combat Overhaul : Armory ┆ armory         ┆   0.2.4 │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌┤
│ Overhaul Library         ┆ overhaullib    ┆   0.2.8 │
╰──────────────────────────┴────────────────┴─────────╯
```
In our above example, we ended up with 2 alchemy mods installed and we only want the latest version. 
Lets remove ONLY Alchemy 1.6.49. You can pass the version with the modid like modid@version to remove a specific version.

```shell
$ Rustique delete -m alchemy@1.6.49
```
```markdown
╭─────────────────────────────────────────────────────────────╮
│ Successfully deleted:   [alchemy@1.6.49:alchemy_1.6.49.zip] │
╰─────────────────────────────────────────────────────────────╯
```

Pretty simple. 

Lets remove all the mods now, lets say we are prepping to use a modpack, which is easy enough.
```shell
$ Rustique delete -a mods
```
```markdown
╭────────────────────────────────────────────────────────────────────────────────────────────────╮
│ Successfully deleted:   [["/home/..../.config/VintagestoryData/Mods/alchemy_1.6.50.zip",       │
│                         "/home/..../.config/VintagestoryData/Mods/armory_0.2.4.zip",           │
│                         "/home/..../.config/VintagestoryData/Mods/combatoverhaul_0.3.9.zip",   │
│                         "/home/..../.config/VintagestoryData/Mods/overhaullib_0.2.8.zip",      │
│                         "/home/..../.config/VintagestoryData/Mods/rustique-sync.json",         │
│                         "/home/..../.config/VintagestoryData/Mods/alchemy_1.6.49.zip"]]        │
╰────────────────────────────────────────────────────────────────────────────────────────────────╯
```
The output will always show you which file it deletes. Notice that here it deletes the `rustique-sync.json` file as well.
This is because without any mods, there is no need to have a synce file thats outdated. 
A new sync file will be built the next time you install a new mod.

#### Errors

If you see the following message when you try to delete something, then you need to run `sync` first. 
Delete requires the information sync provides to ensure it deletes the correct file.

```markdown
2025-06-05T19:13:16.890636Z  WARN main ThreadId(01) "alchemy"@Some("1.6.49") not found
╭────────────────────────────╮
│ Successfully deleted:   [] │
╰────────────────────────────╯
```