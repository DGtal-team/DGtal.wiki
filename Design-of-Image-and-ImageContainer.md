# ImageContainers

* `CImageContainer`: models such that
   + parametrized by types `Domain` and `Value`
   + Should have inner Iterators (so called built-in iterators)
   + Constructed from an instance of domain
      - `ImageContainer(const Domain &)`
   + Accessors/Mutator of image value given
      - `Domain::Point`
      - `Domain::ConstIterator`
      - Built-in Iterators
   + must have an inner type `IsSeparableTag`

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


