ARM allows you to create different selltypes. You can sell a region permanently with a sell-sign, or as a prepaid region with a rent-sign or sell it as a contractregion with a contract-sign.

A region can have more than one sign. But it needs to have at least one. That's why normal players can't remove regionsigns (even if they own the linked region). If the sign would get removed a rentregion could not be extended as easy as it is with a rent-sign. 

That's why it's recommended to never place regionsigns directly in a region.

***
## Sign-Linking-Mode
The fastest way to create some regions that should have the same settings is to use the Sign-Linking-Mode:
### Step 1:
Define your regions with WorldGuard.
### Step 2:
Load or create a [Preset]([*click*](https://github.com/alex9849/advanced-region-market/wiki/Presets)).
### Step 3:
Activate the Sign-Linking-Mode. Use /arm signlinkmode <sellregion/rentregion/contractregion>
### Step 4:
Click into a region to select it.
### Step 5:
Click on a sign to create the region or connect the sign to a already existing region.
If ARM creates a new region it will automatically apply all setting of your preset to the region.
### Step 6:
Repeat step 4 & 5 till done
### Step 7:
Deactivate Sign-Linking-Mode with /arm signlinkmode disable
***

## Sell-Signs
Sell signs are used to sell a region permanently.

That's how you create them:

![https://puu.sh/Bxz1Y/7dc3fe48e6.png](https://puu.sh/Bxz1Y/7dc3fe48e6.png)
### Step 1:
Create a region with WorldGuard

### Step 2 _(optional)_:
_(Optional!)_ [Load a sellpreset or create one]([*click*](https://github.com/alex9849/advanced-region-market/wiki/Presets))

### Step 3:
Place a sign OUTSIDE THE REGION! (Players can't remove them)

### Step 4:
* Line 1: [arm-sell]

* Line 2: the world of the region. If the region is in the same world it can be let empty

* Line 3: the name of the region

* Line 4: the price or an autoprice

### Step 5:
You are done. Now players can buy the region.
Now you can assign a regionkind to the region if you want, so players can find it easier and
you can limitate it better.
You also might change one of the following settings: regionkind, hotel, autoreset, doblockreset
If you have used a preset to create the region these setting have already been applied.

***

## Rent-Signs
Rent signs are used to rent a region (prepaid)

That's how you create them:

![https://puu.sh/AW9lj/30d7ade716.png](https://puu.sh/AW9lj/30d7ade716.png)
### Step 1:
Create a region with WorldGuard

### Step 2 _(optional)_:
_(Optional!)_ [Load a rentpreset or create one]([*click*](https://github.com/alex9849/advanced-region-market/wiki/Presets))

### Step 3:
Place a sign OUTSIDE THE REGION! (Players can't remove them)

### Step 4:
* Line 1: [arm-rent]

* Line 2: the world of the region. If the region is in the same world it can be let empty

* Line 3: the name of the region

* Line 4: PricePerExtend;<the time the region should be extended per click(you can use "s" for seconds, "m" for minutes, "h" for hours, "d" for days")>;<the maximum time the region can be expanded to(you can use "s" for seconds, "m" for minutes, "h" for hours, "d" for days")> (For example: `10;5d;30d` This would mean the region costs 10$ per 5 days and the maximum extend time is 30 days) **or an autoprice**

### Step 5:
You are done. Now players can buy the region.
Now you can assign a regionkind to the region if you want, so players can find it easier and
you can limitate it better.
You also might change one of the following settings: regionkind, hotel, autoreset, doblockreset
If you have used a preset to create the region these setting have already been applied.

***

## Contract-Signs
Contract signs are used to rent a region (contract). This means these regions will extend automatically until the owner runs out of money or terminates the contract of the region or it gets reset by an admin/owner/autoreset.

That's how you create them:

![https://puu.sh/Bxz0F/dbeb00c8c2.png](https://puu.sh/Bxz0F/dbeb00c8c2.png)
### Step 1:
Create a region with WorldGuard

### Step 2 _(optional)_:
_(Optional!)_ [Load a contractpreset or create one]([*click*](https://github.com/alex9849/advanced-region-market/wiki/Presets))

### Step 3:
Place a sign OUTSIDE THE REGION! (Players can't remove them)

### Step 4:
* Line 1: [arm-contract]

* Line 2: the world of the region. If the region is in the same world it can be let empty

* Line 3: the name of the region

* Line 4: PricePerExtend;<the time the region should be extended automatically(you can use "s" for seconds, "m" for minutes, "h" for hours, "d" for days")> (For example: `10;5d` This would mean the region costs 10$ per 5 days (automatic extend) **or an autoprice**

### Step 5:
You are done. Now players can buy the region.
Now you can assign a regionkind to the region if you want, so players can find it easier and
you can limitate it better.
You also might change one of the following settings: regionkind, hotel, autoreset, doblockreset
If you have used a preset to create the region these setting have already been applied.