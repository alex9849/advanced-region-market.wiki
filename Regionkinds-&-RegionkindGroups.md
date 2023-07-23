Regionkinds and RegionkindGroups can be assigned to your regions to group them together and bring them into a context. Regionkinds and RegionkindGroups bring multiple advantages:  
* Show a different item in the GUI depending on the Regionkinds. (_`/arm gui`_)
* Find free regions that belong to a specific Regionkind in the regionfinder. (_`/arm regionfinder`_)
* Limit the number of regions a player is allowed to own, belonging to a specific Regionkind or RegionkindGroup. (_`/arm limit`_)
* Find out how many regions of a specific regionkind are currently in use or for sale. (_`/arm regionstats`_)

Imagine the following scenario: There is a server with many regions. Some of them are user-shops. User-shops can large or small. Others are city-plots for the players to build on. These city-plots are further separated into starter-plots, regular-plots, skyscraper-plots and vip-plots. The following configuration would make sense:  

Create the Regionkinds: `small-shop`, `large-shop`, `starter-plot`, `regular-plot`, `skyscraper-plot` and `vip-plot`.  
Add the RegionkindGroups: `shop`, `city-plot`.  
Now add the Regionkinds `small-shop` and `large-shop` to the RegionkindGroup `shop` and add the Regionkinds `starter-plot`, `regular-plot` and `skyscraper-plot` to the RegionkindGroup `city-plot`.  

It would now be possible for players to use the regionfinder to search for a small-shop region or a stater-plot. It would be possible to give out free starter-regions and limit the players to only own a single one of these regions. It would also be possible to limit the number or regions a player is allowed to own based on a RegionKindGroup. One could for example say that players are only allowed to own three city-plots. But they can decide how to spread their limits on the regionkinds `starter-plot`, `regular-plot` and `skyscraper-plot`.  

This article only covers how to setup RegionKind and RegionKindGroups. To lean more about configuring limit click here: https://github.com/alex9849/advanced-region-market/wiki/Limits

## RegionKind commands

**Creating a Regionkind:**  
Command: `/arm regionkind create <RegionKind Name>`  

***

**List regionkinds:**
Command: `/arm regionkind list`  

***

**Showing information about a Regionkind:**  
Command: `/arm regionkind info`  

Output:  
<img src="https://puu.sh/JM3di/d36837b23e.png" width="600" />  

***

**Changing the display name of a Regionkind:**  
Command: `/arm regionkind setdisplayname <RegionKind> <DisplayName>`  
Changes the displayname of a Regionkind that is shown to the players. This name can also include colors. Commands and configurations will still use the name that the regionkind was created with. 

***

Command: `/arm regionkind setdisplayinlimits Default false`  
Command: `/arm regionkind setdisplayinregionfinder Default false`  
Command: `/arm regionkind addloreline Default <NewLoreLine>`  
Command: `/arm regionkind delete Default`  
Command: `/arm regionkind removeloreline Default 1`  
Command: `/arm regionkind setitem Default BOW`  





<img src="https://puu.sh/JM3e5/a547aaa9ec.png" width="600" />


