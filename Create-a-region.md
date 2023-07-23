ARM allows you to create regions using different selltypes. You can sell a region permanently as a sell-region, or temporary as a prepaid region or as a contractregion.

If a region is being sold by using a sign, the sign should not be placed inside the worldguard region. The reason for that is that players can't remove them.

***
## Sign-Linking-Mode
The fastest way to create some regions that should have the same settings is to use the Sign-Linking-Mode:
1. Define your regions with WorldGuard.
2. Load or create a [Preset] [*click*](https://github.com/alex9849/advanced-region-market/wiki/Presets).
3. Activate the Sign-Linking-Mode. Use /arm signlinkmode <sellregion/rentregion/contractregion>
4. Click into a region to select it.
5. Click on a sign to create the region or connect the sign to a already existing region. If ARM creates a new region it will automatically apply all setting of your preset to the region.
6. Repeat step 4 & 5 till done
7. Deactivate Sign-Linking-Mode with /arm signlinkmode disable
***

## Sellregion
Sell a region as a sellregion to sell the region permanently.

### That's how you create them:
![https://puu.sh/Bxz1Y/7dc3fe48e6.png](https://puu.sh/Bxz1Y/7dc3fe48e6.png)
1. Create a region with WorldGuard
2. _(Optional!)_ Load a sellpreset or create one [*click*](https://github.com/alex9849/advanced-region-market/wiki/Presets).
3. Place a sign OUTSIDE THE REGION! (Players can't remove them)
4.
* Line 1: [arm-sell] or [arm-s]
* Line 2: The world of the region. If the region is in the same world it can be let empty
* Line 3: The name of the region. If the sign in placed within the region, this line can be let empty
* Line 4: The price or an autoprice. If let empty, price of the currently loaded preset (if loaded) or the default autoprice from the config.yml will be used.
5. You are done. Players can buy the region now. You can also further configure your region. The current region-settings can be viewed with `/arm info <regionId>`. If you had a preset loaded while creating the region, the setting of the preset have already been applied.

***

## Rentregion
Sell a region as a rentregion to rent it to a player. (prepaid)

### That's how you create them:
![https://puu.sh/AW9lj/30d7ade716.png](https://puu.sh/AW9lj/30d7ade716.png)
1. Create a region with WorldGuard
2. _(Optional!)_ Load a rentpreset or create one [*click*](https://github.com/alex9849/advanced-region-market/wiki/Presets).
3. Place a sign OUTSIDE THE REGION! (Players can't remove them)
4.
* Line 1: [arm-rent] or [arm-r]
* Line 2: the world of the region. If the region is in the same world it can be let empty
* Line 3: the name of the region
* Line 4: PricePerExtend;ExtendTime;MaxExtendTime _(**or an autoprice**)_
    * **ExtendTime:** The amount of time that the region should be extended per extend. To define the amount of time use "s" for seconds, "m" for minutes, "h" for hours and "d" for days. 
    * **MaxExtendTime:** The maximum time the region payed in advance. To define the amount of time use "s" for seconds, "m" for minutes, "h" for hours and "d" for days.
    * **Example:** 10;5d;30d This would mean the region costs 10$ per 5 days and the maximum extend time is 30 days)
5. You are done. Players can buy the region now. You can also further configure your region. The current region-settings can be viewed with `/arm info <regionId>`. If you had a preset loaded while creating the region, the setting of the preset have already been applied.

***

## Contractregion
Contractregions are used to rent a region temporarily, but with the region automatically extending itself.  
The region will extend itself automatically until one of the following events occurs:
* The owner runs out of money and can't pay for the next rent.
* The owner terminated the contract of the region and the region timer is up.
* The region gets reset by an admin the owner or because auto inactivity.

### That's how you create them:
![https://puu.sh/Bxz0F/dbeb00c8c2.png](https://puu.sh/Bxz0F/dbeb00c8c2.png)
1. Create a region with WorldGuard
2. _(Optional!)_ Load a contractpreset or create one [*click*](https://github.com/alex9849/advanced-region-market/wiki/Presets).
3. Place a sign OUTSIDE THE REGION! (Players can't remove them)
4.
* Line 1: [arm-contract] or [arm-c]
* Line 2: the world of the region. If the region is in the same world it can be let empty
* Line 3: the name of the region
* Line 4: PricePerExtend;ExtendTime _(**or an autoprice**)_
    * **ExtendTime:** The amount of time that the region should be extended per extend. To define the amount of time use "s" for seconds, "m" for minutes, "h" for hours and "d" for days. 
    * **Example:** 10;5d This would mean the region costs 10$ per 5 days)
5. You are done. Players can buy the region now. You can also further configure your region. The current region-settings can be viewed with `/arm info <regionId>`. If you had a preset loaded while creating the region, the setting of the preset have already been applied.