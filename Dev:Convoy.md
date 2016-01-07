
### Route 

1. **create some roads** between cities ( start from `BoC.Engine.Economy.Route` )
  * it is assumed that one route is always between just two cities (on each end) and it is oriented ( for later use it is important if convoys goes from A-to-B or B-to-A direction ) 
  * road should be added to `public Set<Route> routes;` of `BoC.Engine.City`
    * probably we should add it also to `public static HashMap< String, Route> routes` in `BoC.Engine.Globals()`
  * More difficult is specify through which map sites it should go ( see `BoC.Engine.WorldMap` and `BoC.Engine.Site` ). It is for further discussion how exactly specify and store the sites. We should probably store it as array `Site []` for run-time speed, but also `LinkedList<Site>` or `ArrayList<Site>` make sense to allow fast editing capability. 
  * _( optionally )_ add road creation functionality to editor. Again, It should be easy to add route by clicking on two cities, see `BoC.MapEditor.EditorUI`. A bit more harder would be draw the exact path through which map sites it goes. 
  * Route should extend `BoC.Engine.GameObject` class or implement `BoC.utils.StringIO` interface; add appropriate `fromString()` and `toString()` functions into Route class which allow initialization of route by string and it's storage to string ( in similar way as there are for other game ojects such as cities; see that for reference )
  * load it from file 
     * usefull functions are in `BoC.utils.FileSystem`
     * it should load all roads on Game initialization in similar way how other game objects are initialized ( see. BoC.Engine.Globals.initGame() )
2. **make roads render** 
  * put appropriate `public void paint( GraphicsCanvas canvas )` into Route class and than call it from  `BoC.Engine.GraphicsCanvas.paint()`

### Convoy 

3. Modify `BoC.Engine.Economy.Convoy` such that it do following:
  * It is **created in one city** ( e.g. Prague ) and loaded by some commodities ( see `public HashMap<ComodityType,ComodityManager> comodities;` in `BoC.Engine.City` ) so that this amount of commodity is subtracted from amount stored in the city. It should check if there is enough stored and never take more than there is.
  * **The Convoy is attached to particular route** ( e.g. one connecting Prague to Paris ). i.e. the convoy should be added to `Set<Convoy>  convoys;` in Route class and the road to `public Route    route;` in Convoy class
  * **Make the convoy move** ( by putting appropriate functions into Route and Convoy class, than call it from `BoC.Engine.Globals.update()` )
  * **Make the convoy render** as it is moving 
    * again put appropriate `public void paint( GraphicsCanvas canvas )` into Convoy class and call it from `Route.paint()` or directly from `BoC.Engine.GraphicsCanvas.paint()`  
  * **check when the Convoy arrive to other city** (to the end of the route)
     * when arrived the **commodities it contains are added to the destination city** store ( `City.comodities` )
     * the **Convoy is removed** by removing all references to it ( e.g. from `Route.convoys`, and / or `Globals.convoys` ) to let the JVM GarbageCollector remove it from memory
        * _it would be good to check if there is no memory leak ( if after creating and finishing e.g. 100000 Convoys they were properly cleaned from memory by JVM GarbageCollector )_

## More ?

* make some info table which informs user about the moving convoys and workload on roads. ( as a reference can be used `BoC.GUI.ArmyView` and `BoC.GUI.BrigadeTableModel` )

### Events to trigger convoy creation in game
 * **manual trigger** - make some User Interface functions which can allow player manually create a convoy. ( see `BoC.Game.GameUI` )  
 * **automatic trigger** - if in one city on particular route is excess of some commodity (more supply than demand ) and in other neighbouring city (other end of route) is shortage ( more demand than supply )
   * however this would require some model of economy first ( to determine _supply_, _demand_, _excess_, _shortage_ )
   * also there should be mechanism which assume if the transport is worth the time and cost ... to prohibit moving commodities back and forth uselessly

### Interaction of convoy with armies ?
* Army can block or destroy a route, or it can pirate the convoy on it.