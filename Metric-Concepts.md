The aim of this page is to refine the concepts associated with distances, metrics and separable metrics used in the volumetric package.

Following  [wikipedia/mathworld](http://en.wikipedia.org/wiki/Metric_(mathematics)) definitions:

# `CLocalPremetric`
* Point: type of points 
* Value: distance value unsigned scalar type
* should have a method `distanceNe(x,nx)` returning a instance of `Value` for a pair of points x,nx where nx is a neighbor of x 
* Semantic:
  * distance(x,y) == NumberTraits<Value>::ZERO if and only if x==y
  * distance(x,nx) >= 0; (ok if Value is unsigned)

_example of local distance_: chamfer masks, FMM distance, ...

# `CPremetric`
* Refinement of CLocalPremetric
* should have a method `distance(x,y)` returning a instance of `Value` for a pair of points x,y
* Semantic:
  * distance(x,y) >= 0; (ok if Value is unsigned)

#`CMetric`
* Refinement of CPremetric such that distance(x,z) <= distance(x,y) + distance(y,z)

#`CMetricInducedByNorm`
* x,y belong to a vector space.
* Refinement of CMetric such that 
  * distance(l.x,l.y) = |l|.distance(x,y)
  * distance(x+u,y+u) = distance(x,y)
  

#`CSeparableMetric`
* Refinement of CMetric
* Must have the "separability" property (for a straight line _l_ and two points _x_ and _y_, intersection of Voronoi cells with _l_ is consistent with the order of orthogonal projection of _x_,_y_ onto _l_).

_example of models_: l_p metrics, l_infty, chamfer metrics...


# Algorithms



## Distance Transform

 - for CLocalDistance: Dijkstra-like propagation algorithm, sub mask raster scan approach
 - for CSeparableMetric: separable decomposition

## Voronoi map

  - Ok for CSeperableMetric
  - Should be ok for Dijkstra-like algorithms

## Power map
May be specific for l_p metrics

## Reverse DT
Problem setting: given a set of points+distance, reconstruct the shape defined as the union of balls (for the given distance/metric)

## Medial Axis

## Out-of core stuffs