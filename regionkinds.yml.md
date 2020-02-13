Regionkinds are used to group regions. There are many possibilities with regionkinds. For example, can you limit the maximum amount of regions a player can buy with regionkinds. Players have also the option to search for free regions. Regionkinds help them to find the right region that fits their needs. You as an admin can run massactions. For example set the flagGroup for all regions wit a specific regionkind at once.

    RegionKinds:
      starter:
        item: WOODEN_SHOVEL
        displayName: 'Starter-Region'
        displayInLimits: true
        displayInGUI: true
        paypackPercentage: 50
        lore:
        - 'A region for everyone'
      small:
        item: STONE_SHOVEL
        displayName: 'Small-Region'
        displayInLimits: true
        displayInGUI: true
        paypackPercentage: 50
        lore:
        - 'A bit larger and good for small'
        - 'groups'
A region can have a regionkind. If it has, members can find it by searching for a free region with a specific kind via command or GUI. You have to select a MATERIAL that will be shown as an icon for the region and regionkind in the GUI.
You find a list of all Materials here: [*click*](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)
A regionkind also needs to have a displayname. The displayname is the name of the regionkind that will be shown to players. It can have color codes and blank-spaces.
If users have the permission `arm.member.sellregion` they can sell their region back to the server. The number behind `paypackPercentage` is the percentage from the price they will get back if they sell the region.
You can also write a description for the regionkind, that will be shown in the lore of the item in the GUI.
If you set `activateRegionKindPermissions` to `true` your players are goint to need the permission `arm.buykind.REGIONKINDNAME` to buy these regions!

***
**Default regionkind**

    DefaultRegionKind:
      DisplayName: Default
      Item: RED_BED
      Lore:
      - 'very default'
      DisplayInLimits: true
      DisplayInGUI: false
      PaypackPercentage: 50
The default regionkind is the regionkind every region gets if it has no regionkind. It gets configured like all other regionkinds, but it can be hidden if you don't want players to notice it. With `DisplayInLimits` you can select if it should be shown if a player wants to see his limits (with /arm limit). With `DisplayInGUI` you can select if it should be shown in the regionfinder GUI.

***
**Subregion regionkind**

    SubregionRegionKind:
      DisplayName: Default
      Item: PLAYER_HEAD
      Lore:
      - 'very subregion'
      DisplayInLimits: true
      DisplayInGUI: false
      PaypackPercentage: 0
The subregion regionkind is the regionkind that will be used for subregions. Subregions will always get that regionkind. It can't be changed. If you set `activateRegionKindPermissions` to `true` your players are goint to need the permission `arm.buykind.subregion` to buy these regions!