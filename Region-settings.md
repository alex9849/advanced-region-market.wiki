Each region provides a variety of settings that change the behavior of the region. In the following an explanation for all available region-options is given. Let's get started!  

### Getting the current information
When typing in `/arm info <regionId>`, the plugin will output all important options that are currently applied to the region. For example: An output for a rent region could look like this:  

<img src="https://puu.sh/JM2ue/d68065b23a.png " width="800" />

In the `regions.yml`, the same region would look very much like this:
````YAML
Regions:
  world:
    test1:
      sold: false
      paybackPercentage: 0
      isHotel: false
      lastreset: 0
      lastLogin: 0
      maxMembers: -1
      regiontype: rentregion
      price: 1.0
      signs:
      - world;-213.0;70.0;272.0;WALL;SOUTH
      kind: medium
      flagGroup: Default
      inactivityReset: true
      entityLimitGroup: Default
      autorestore: true
      allowedSubregions: 0
      userrestorable: true
      boughtExtraTotalEntitys: 0
      isprotectionofcontinuance: false
      boughtExtraEntitys: []
      extendTime: 60000
      payedTill: 1688316736817
      maxExtendTime: 300000
````