A common requirement of server admins is that they want to limit the number of regions that a player can own at a time. Region-limits can be configured within the `config.yml` at the `Limits`-section.  
Before reading this article it is highly recommended to read the article about RegionKinds and RegionKindGroups here: https://github.com/alex9849/advanced-region-market/wiki/Regionkinds-&-RegionkindGroups  

The following configuration snippet contains 3 limit-groups named `member-group`, `veteran-group` and `vip-group`:

    Limits:
      member-group:
        total: -1
        regionkinds:
          starter: 1
          vip: 0
        regionkindgroups:
          city-plot: 3
          shop: 2
      veteran-group:
        total: -1
        regionkinds: {}
        regionkindgroups:
          city-plot: 5
          shop: 2
      vip-group:
        total: -1
        regionkinds:
          vip: 2
        regionkindgroups: {}

Imagine the following scenario from the RegionKind article: There is a server with many regions. Some of them are user-shops. User-shops can be large or small. Others are city-plots for the players to build on. These city-plots are further separated into starter-plots, regular-plots, skyscraper-plots and vip-plots. The following configuration would make sense:  

Create the Regionkinds: `small-shop`, `large-shop`, `starter`, `regular`, `skyscraper` and `vip`.  
Add the RegionkindGroups: `shop`, `city-plot`.  
Now add the Regionkinds `small-shop` and `large-shop` to the RegionkindGroup `shop` and add the Regionkinds `starter`, `regular` and `skyscraper` to the RegionkindGroup `city-plot`.  
This means 