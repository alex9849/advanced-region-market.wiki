Welcome to the wiki of AdvancedRegionMarket! Here you will find everything you need to know about ARM. :)

AdvancedRegionMarket allows you to sell and rent WorldGuard-regions. You are able to create sell, rent and contract signs which can be clicked by users to buy the linked regions. Mostly everything is customizable via config.yml or messages.yml.

***

**Features:**
* Create Sell-Signs, which can be clicked by a user in order to buy a region permanently.
* Create Rent-Signs, which can be clicked to rent a region for a specific time. Click the sign again to extend the rent time. Every Rent-Sign has an option for a maximum rent time. Users can't extend their regions for more than this maximum rent time.
* Create Contract-Signs, which can be clicked to rent a region. Unlike Rent-Regions Contract-Regions will extend themselves automatically till the owner terminates the contract of the region or runs out of money.
* Admins can set an "hotel"-option so members and owners of it can only break blocks they placed. (good for hotels)
* Create regionkinds. Regionkinds can be assigned to regions in order to classify them. Every regionkind has an icon that will be shown in the GUI and a description. Users can also search for a free region with a specific regionkind.
* ARM has a dynamic GUI which can be accommodated to every servers need. Depending on the permissions of a player, buttons can be hidden or shown. Afterwards ARM will rearrange the items in the GUI. It's also possible to deactivate complete submenus like the Region Manager (Owner/Members) or the regionfinder.
* Owners can (if they have permission) reset their complete region (with a warning) via GUI and command. Admins can set a cooldown for this in the config.yml.
* Owners can give their region back to the server (if they have permission) via GUI. The region owners will get a specific percentage of the buying price back (only for sell and rent regions) that can be set in the config.yml.
* Owners can add and remove members from their regions.
* Owners can promote members of their region to owners.
* Admins can set permissions to allow only specific groups to buy specific regionkinds
* Admins can set an autoprice in the config.yml. ARM can afterwars calculate the price of a sell region by its volume, by its square meters or static
* ARM can reset regions if the owner of it wasn't online for a specific amount of days.
* ARM can warn members of a region if the owner wasn't online for a specific amount of days and allow them to assume the region a new owner.
* Autoreset and takeover can be disabled for every region.
* ARM can update the last login date that is used for takeover and autoreset with an extra bungeecord plugin.
* ARM is fully tested and compatible with FastAsyncWorldedit (and of course with normal WorldEdit too) in order to regenerate large regions faster.
* Admins can define limit-groups and assign them to players. Limit-groups are used to prevent players from buying too many regions.
* All messages are fully customizable via config
* Players can (if they have permission) teleport them to a region. ARM will automatically search a save point in the region to teleport the players to it. Admins can also set a point manually
* Admins can define presets that can be loaded and applied to every region they define. This allows a faster setup of the regions
* ARM can autocomplete all commands from it. It will only autocomplete commands a player has permission for and only suggest regions or regionkinds or ... he has permission for
* Admins can see how many regions are available and how many are used by sell-type and regionkind (per command)
* Members can create, manage and sell a specific amount of subregions, that can be set by the admin
* Sign-Linking-Mode that allows the create new regions in seconds
* Mass actions. Admins can change settings for a complete group of regions

***

**Dependencys:**
You need to have the following plugins installed on your Server:

* Vault (https://dev.bukkit.org/projects/vault)
* An economy plugin vault can hook in
* Worldguard (https://dev.bukkit.org/projects/worldguard)
* WorldEdit (https://dev.bukkit.org/projects/worldedit)

***

**How to install:**

[--> Go to article -->](https://gitlab.com/alex9849/advanced-region-market/wikis/Install-the-plugin)