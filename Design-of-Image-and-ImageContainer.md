# ImageContainers

* `CImageContainer`: models such that
   + parametrized by types `Domain` and `Value`
   + Should have inner Iterators (so called built-in iterators)
   + Constructed from an instance of domain
   + Accessors/Mutator of image value given
      - `Domain::Point`
      - `Domain::ConstIterator`
      - Built-in Iterators

* `CSeparableImageContainer`: models such that
   + Refinement of `CImageContainer`
   + Contains built-in iterators on 1D slices of the Domain 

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
   + 

