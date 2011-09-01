* An `Image` represents an association between domain points and values. The `Image` lies in a `Domain`
* `Image` may appear in different context: 
    - as classical representation of images as functions [0...n]^d -> Value
    - as the result of an IO image file reader
 
* `Images` have several containers, which satisfy the concept `CImageContainer`. 
* An `Image` references smartly its container so as to be "light". 
* `Image<TImageContainer>` is a proxy class to a `ImageContainer` with:
    + inner types:
        - Self
        - `ImageContainer`
        - Domain, Point, Value provided by the container
        - ConstIterator: iterator for visiting (provided by the container, or copied)

    + methods
        - constructors: default, copy, const ImageContainer & (copied), ImageContainer* (acquired).
        - `container() const` and `container()` : return a (const or not) ImageContainer&
        - `begin() const`, `end() const` : wrappers to container methods.

    + data
        - `CowPtr<ImageContainer>`

* A `CImageContainer` is a concept:
    + inner types:
        - Domain: specifies the digital domain in which the imager is embedded.
        - Value : type of image values
        - `IsSeparableTag`
        - `ConstIterator` & `Iterator`: built-in iterators to visit all pixels 
    + methods:
        - `setValue()`: from `Point`, `ConstIterator`, `Iterator`, `Domain::XXXIterator`
        - `operator()( pos, value )` : `Value` with pos from `Point`, `ConstIterator`, `Iterator`, `Domain::XXXIterator`
        - `begin() const` : `ConstIterator`
        - `end() const` : `ConstIterator`
        - `begin() ` : `Iterator`
        - `end()` : `Iterator`
    + models:
        - ImageContainerBySTLVector
        - ImageContainerBySTLMap
        - TiledImageContainer ? 
        - ...
* `CSeparableImageContainer`: models such that
   + Refinement of `CImageContainer`
   + Contains built-in iterators on 1D slices of the Domain 
   + `typedef IsSeparableTag DGtal::TagTrue;`


#deprecated

* `CSeparableImageContainer`: models such that
   + Refinement of `CImageContainer`
   + Contains built-in iterators on 1D slices of the Domain 
   + `typedef IsSeparableTag DGtal::TagTrue;`

# Image

* `CImage`: models such that
   + Proxy of a model of  `CImageContainer`, hence copy Accessors/Mutators on `Domain::Point` and `Domain::XXXIterator`, copy of built-in iterators `begin()` and `end()`
 
   + (template) parametrized by a model of `CImageContainer`
   + Constructors:
      - From an instance of ImageContainer `Image(const ImageContainer & anImageC)` which implies a copy of the data
      - From a `Image(CowPtr<ImageContainer> &ImagePointer)
      - From a `Image(ImageContainer *)`
      - From an instance of domain `Image(const Domain &)` which implies a ImageContainer creation.
   + Contains a member which is a copy-on-write pointer of the container 
   + Contains a mechanism to expose 1D slices iterators: specilized structure that will swith between built-in 1D slice iterator of the container and Domain 1D slice iterator (subrange) (according to `IsSeparableTag` type)
  

* `CTiledImage`: Refinement of CImage
    + implement a mechanism to decompose the domain (so called **global domain**) into subdomains (so called **local domains**) with associated ImageContainers.
    + When accessing to a data we have an identification of the corresponding local domain, if the **data


