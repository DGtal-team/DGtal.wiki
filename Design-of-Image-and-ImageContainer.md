* An `Image` represents an association between domain points and values via an `ImageContainer`
* `Image` may appear in different context: 
    - as classical representation of images as functions [0...n]^d -> Value
    - as the result of an IO image file reader
    - ...

* `Images` have several containers, which satisfy the concept `CImageContainer`. 
* An `Image` references smartly its container so as to be "light". 
* An `Image` is a model of `CConstRange`
* `Image<TImageContainer>` is a proxy class to a `ImageContainer` with:
    + inner types:
        - `Self`
        - `ImageContainer`
        - `Domain`, `Point`, `Value` provided by the container
        - `ConstIterator`: iterator for visiting (built-in iterator from containerprovided by the container, or copied)

    + methods
        - constructors: default, copy, const ImageContainer & (copied), ImageContainer* (acquired).
        - Accessors/mutators copied from ImageContainer (proxy)
        - `container() const` and `container()` : return a (const or not) ImageContainer&
        - `begin() const`, `end() const` `rbegin() const`, `rend() const` : wrappers to container methods (requirement since model of `CConstRange`).
        - Contains a mechanism to expose 1D slices iterators: specialized structure that will with between built-in 1D slice iterator of the container and Domain 1D slice iterator (subrange) (according to `IsSeparableTag` type)

    + data
        - `CowPtr<ImageContainer>`

* A `CImageContainer` is a concept:
    + Refinement of the concept `CRange`
    + inner types:
        - `Domain`: specifies the digital domain in which the imager is embedded.
        - `Value` : type of image values
        - `IsSeparableTag`
        - `ConstIterator` & `Iterator`: built-in iterators to visit all pixels 
        - `ConstIterator` & `Iterator`can be constructed from a `Domain:Point`
    + methods:
        - `setValue(pos, value)`: from `Point`, `ConstIterator`, `Iterator`, `Domain::XXXIterator`
        - `operator()( pos)` : `Value` with pos from `Point`, `ConstIterator`, `Iterator`, `Domain::XXXIterator`
        - `begin(), end(), rbegin(), end()  : since refinement of `CRange`
    + models:
        - ImageContainerBySTLVector
        - ImageContainerBySTLMap
        - TiledImageContainer ? 
        - ...
* `CSeparableImageContainer`: models such that
   + Refinement of `CImageContainer`
   + Contains built-in iterators on 1D slices of the Domain 
   + `typedef IsSeparableTag DGtal::TagTrue;`


#Misc

* Examples:
``
    Domain domain(a,b);
    ImageContainerBYSTLVector<Domain, Value> aContainer(domain)
    Image aImage( &aImageContainer)
    aImage.setValue( Point(34,5,6), 13) 
    aImage.container().setValue( Point(34,5,6), 56)
``

* TiledImageContainer:
      + Constructed on a domain (so-called **global domain**) and provide a mechanism to decompose it into local subdomains with `acquire()` `release()` methods to "load" a subblock (IO, allocation,...) or "unload" it (IO, free,..)







