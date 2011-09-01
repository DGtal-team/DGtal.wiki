* A `DigitalSurface` represents a set of surfels (n-1 cells) which are connected through an adjacency relation. The digital surface has an orientation. The `DigitalSurface` lies in some cellular grid space KSpace.
* DigitalSurfaces may appear in different context: 
    - as the boundary of a digital object
    - as a set of signed surfels
    - as a connected boundary of some implicitly defined shape.
* Therefore, DigitalSurfaces have several containers, which satisfy the concept `CDigitalSurfaceContainer`. 
* A `DigitalSurface` references smartly its container so as to be "light". 
* `DigitalSurface<DigitalSurfaceContainer>` is a proxy class to a `DigitalSurfaceContainer` with:
    - constructors: default, copy, const DigitalSurfaceContainer & (copied), DigitalContainer* (acquired).
    - data `CowPtr<DigitalSurfaceContainer>`
    - inner type KSpace: == `DigitalSurfaceContainer::KSpace`
    - inner type Cell, SCell deduits du conteneur
    - a model of CGraph (Vertex, etc)
    - ...
* A `CDigitalSurfaceContainer` is a concept:
    + inner types:
        - KSpace: specifies the cellular space in which the digital surface is embedded.
        - Cell, SCell: which should be equal to KSpace::Cell, KSpace::SCell
        - Surfel : must be SCell compatible (generally SCell itself).
        - `SurfelConstIterator`: iterator for visiting all surfels. 
        - `DigitalSurfaceTracker`: tracker for visiting surface.
    + methods:
        - `space() const`: `const KSpace &`
        - `isInside( SCell& )` : bool
        - `begin() const` : `SurfelConstIterator`
        - `end() const` : `SurfelConstIterator`
    + models:
        - ObjectBoundary: the digital surface is defined as the boundary of a digital object.
        - ImplicitDigitalSurface: the digital surface is defined with a Surfel and a PointPredicate. It is connected.
        - ExplicitDigitalSurface: the digital surface is defined as a set of `Surfel`s.
        - ...
    + data (just for information, not required)
        - `const KSpace & mySpace`
* A DigitalSurfaceTracker is defined through the concept CDigitalSurfaceTracker
    + inner types:
        - `DigitalSurfaceContainer`
        - `Surfel`
    + methods:
        - copy constructor
        - `surface() const` : `DigitalSurfaceContainer &`
        - `current() const` : `Surfel`
        - `orthDir() const` : `Direction` orthogonal direction to current surfel.
        - `move( const Surfel & s )` : moves the tracker to the given valid surfel ( Pre-cond `surface().isInside( s )` )
        - `adjacent( Surfel & s, Direction d, bool pos )` : uint8. s is the adjacent surfel to `current()` if it exists (different from 0). the returned value is n=1-3, n being the nth follower.
    + models:
        - ObjectBoundaryTracker, ImplicitSurfaceTracker, ExplicitSurfaceTracker

    




