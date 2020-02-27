**Maven Dependency**  

At first, you have to add Advanced-Region-Market as a dependency to your project. If you use maven you have to add the Advanced-Region-Market repository:  
```mxml
<repositories>
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>
</repositories>
```  

Afterwards, you have to add Advanced-Region-Market as a dependency to your project:  
```mxml
<dependencies>
	<dependency>
	    <groupId>com.github.alex9849</groupId>
	    <artifactId>advanced-region-market</artifactId>
	    <version>2.1.5</version>
	</dependency>
</dependencies>
```  
You can use every released version beginning at 2.1.5
  
**API**  
You can program your own plugins that make use of AdvancedRegionMarket by using its API.
There are some events that can be used:
*  AddRegionEvent *(Is called if a new region gets added to ARM)*
*  BuyRegionEvent *(Is called if a region gets bought)*
*  ExtendRegionEvent *(Is called if a rentregion or contractregion gets extended)*
*  RemoveRegionEvent *(Is called if a region gets removed from ARM)*
*  ResetBlocksEvent *(Is called if a region gets resetted)*
*  UnsellRegionEvent *(Is called if a region gets unsold)*
*  UpdateRegionEvent *(Is called if a region gets maked as unsaved)*  
All events are cancelable.

Examples:  
Get all regions that contain a specitic location:  
`AdvancedRegionMarket.getRegionManger.getRegionsByLocation(Location);`

Get all regions:  
`AdvancedRegionMarket.getRegionManger.getObjectListCopy();`

Get all rentregions:  
`AdvancedRegionMarket.getRegionManger.getRegionsBySelltype(SellType.RENT);`