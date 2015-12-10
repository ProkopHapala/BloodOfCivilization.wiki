# To Do

### Short Term 
* **Mouse interaction** ( Army.move_army_to_target )
* Some **GUI** ( info boxes, spreadsheets )
* **Icons**
  * create `Sprite` structure where is stored transformed image ( rescaled, rotated, filtered ) image with it full-sized source image 
  * each `GameObject` can has optinal `Sprite` ? ( possibly also default static ? )
  * do icons for Army and City
* Inherience structure of `Goods` ( Commodity(storable(e.g.coal),flowing(e.g.electricity), permanent(stationary(ProductionTool),vehicle(path,terrain(Military))) )
  * Should it be parent or interface ? ( CombatantType? Military train? )
* **Map editor** 

### Long Term
* **Model of economy**
  * **price model** - computed based on supply&demand 
    * optimization of production ( based on market economy supply&demand  )

# considerations
* **Using spreadsheet**
  * **JTable**: http://docs.oracle.com/javase/tutorial/uiswing/components/table.html
  * Store basic parameters of `GameObject`-derived classes (Comodities, military units ...) as a JTable ? What will be the performance ? 
  * make GameObject implement interface TabeModel https://docs.oracle.com/javase/8/docs/api/javax/swing/table/TableModel.html 
* Serialization 
  * How serialization internally works: 
     * http://stackoverflow.com/questions/17102207/how-java-serialization-works-internally
     * https://www.youtube.com/watch?v=nJrbbmySI70
  * Guide about serialization http://www.javapractices.com/topic/TopicAction.do?Id=45
