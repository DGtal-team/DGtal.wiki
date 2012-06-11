Discussion on the new design of Display3D/Viewer3D

# Wishes

* Be able to display fundamental objects (point,..)
* Be able to display complex shapes (digitalsurface as a true _surface_, ...)
* Keep Mode/Style things as designed for Board2D
* Have a general notion of 3D Scenes
  * camera/light models
  * possibility to export the scene (VrML, x3D,xml,...)
* Interactors
  * be able to click on the viewer and to get the _associated_ geometrical elements 
     * eg. for point we get a point, for surface (clicking on a bel) -> bel (or iterator on the bel)
  * to be able to move selected bel through iterator on surface with keyboard (It was fine with previous work with QGLviewer and ImaGene) (BK). 
  * update colors/properties of an element _online_
  * to associate a callback to a given primitive and event. For each primitive, the targeted element should be returned.

* Loading exported set of primitive using boost serialization ? (I tested with imagine it was very efficient).
* Export scene in pdf3d ;)
* Export for display with webGL for html 5 display.

* _Animators_
  * ...
* Styles in 3D
  * related to diffuse/specular colors, brightness, normals, texture ?
  * e.g., we should be able to give a function f: cell -> Color to specify the color of each cell of a given surface, same for normals
  * I am not sure that the 2D style mechanism can be translated as is.




# Proposals


For any model of CDrawable...3D
  * draw method
  * defaultStyle
  * marker (aka ID) (or a tree of marker for recursively drawn object)
  * have to possiblity to create a "callback" on a marker (callback to be called when picking)
    


