A common requirement of server admins is that they want to limit the number of regions that a player can own at a time. Region-limits can be configured within the `config.yml` at the `Limits`-section.  
Before reading this article it is highly recommended to read the article about RegionKinds and RegionKindGroups here: https://github.com/alex9849/advanced-region-market/wiki/Regionkinds-&-RegionkindGroups  

The following configuration snipped contains 3 limit-groups named `newbie-group`, `member-group` and `vip-group`:

    Limits:
      newbie-group:
        total: 1
        regionkinds:
          Default: -1
          starter: 1
          small: 3
          medium: 5
          large: 0
          shop: 1
        regionkindgroups:
          citybuild-plot: 4
      member-group:
        total: 10
        regionkinds:
          Default: -1
          starter: 1
          small: 2
          medium: 1
          large: 1
          shop: 1
        regionkindgroups: {}
      vip-group:
        total: -1
        regionkinds:
          Default: -1
          starter: 1
          small: 2
          medium: 2
          large: 2
          shop: 2
        regionkindgroups: {}