# To Do

### Short Term 
* do icons for Army and City
* Inherience structure of `Goods` ( Commodity(storable(e.g.coal),flowing(e.g.electricity), permanent(stationary(ProductionTool),vehicle(path,terrain(Military))) )
   * Should it be parent or interface ? ( CombatantType? Military train? )

### Long Term
* **Model of economy**
  * **price model** - computed based on supply&demand 
    * optimization of production ( based on market economy supply&demand  )

# considerations
* each `GameObject` can has optinal `Sprite` ? ( possibly also default static ? )
* Serialization 
  * `transient` keyword for temporary variables ( transient properties are not stored when doing serialization )
  * How serialization internally works: 
     * http://stackoverflow.com/questions/17102207/how-java-serialization-works-internally
     * https://www.youtube.com/watch?v=nJrbbmySI70
  * Guide about serialization http://www.javapractices.com/topic/TopicAction.do?Id=45
