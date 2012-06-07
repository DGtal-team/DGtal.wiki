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
  * update colors/properties of an element _online_

* _Animators_
  * ...

# Proposals


For any model of CDrawable...3D
  * draw method
  * defaultStyle
  * marker (aka ID) (or a tree of marker for recursively drawn object)
  * have to possiblity to create a "callback" on a marker (callback to be called when picking)
    


