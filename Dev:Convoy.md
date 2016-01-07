
### Route 

1. **create some roads** between cities ( start from `BoC.Engine.Economy.Route` )
  * e.g. load it from file ( usefull functions in `BoC.utils.FileSystem` )
  * in similar way how other game objects are initialized ( see. BoC.Engine.Globals.initGame() )
  * it is assumed that one route is always between just two cities (on each end) and it is oriented ( for later use it is important if convoys goes from A-to-B or B-to-A direction ) 
2. **make roads render** 
  * put appropriate `public void paint( GraphicsCanvas canvas )` into Route class and than call it from  `BoC.Engine.GraphicsCanvas.paint()`

### Convoy 

3. Modify `BoC.Engine.Economy.Convoy` such that it do following:
  * It is **created in one city** ( e.g. Prague ) and loaded by some comodities ( `public HashMap<ComodityType,ComodityManager> comodities;` in `BoC.Engine.City` ) so that this amount of commodity is substracted from amount stored there. It should check if there is enought stored and nover take more than there is.
  * **The Convoy is attached to particular road** ( e.g. one connecting Prague to Paris ). i.e. the convoy should be added to `Set<Convoy>  convoys;` in Route class and the road to `public Route    route;` in Convoy class
  * **Make the convoy move** ( by putting appropriate functions into Route and Convoy class, than call it from `BoC.Engine.Globals.update()` )
  * **Make the convoy render** as it is moving 
    * again put appropriate `public void paint( GraphicsCanvas canvas )` into Convoy class and call it from `Route.paint()` or directly from `BoC.Engine.GraphicsCanvas.paint()`  
  * check when the Convoy arrive to other city (to the end of the route)
     * when arrived the commodity is added to the other city store
     * the Convoy is removed by removing all references to it ( e.g. from `Route.convoys`, and / or `Globals.convoys` ) to let the JVM GarbageCollector remove it from memory
        * _it would be good to check if there is no memory leak ( if after finishing e.g. 100000 Convoys they were properly cleaned from memory by JVM GarbageCollector )_

## More

* make some info table which informs user about the movind convoys and workload on roads. ( as a reference can be used `BoC.GUI.ArmyView` and `BoC.GUI.BrigadeTableModel` )

### Add Route creation functionality to Editor
  * it should be easy to add route by clicking on two cities, see `BoC.MapEditor.EditorUI`

### Events to trigger convoy creation in game
 * if in one city on particular route is excess of some commodity (more supply than demand ) and in other neighboring city (other end of route) is shortage ( more demmand than supply )
   * however this would require some model of economy first ( to determine _supply_, _demmand_, _excess_, _shortage_ )
   * also there should be mechanism which assume if the transport is worth the time and cost ... to prohibit moving commodities back and forth uselessly
 * make some User Interface functions which can allow player manually create a convoy. ( see `BoC.Game.GameUI` )  

### Interaction of convoy with armies ?
* Army can block or destroy a route, or it can pirate the convoy on it.