# ImageContainers

* `CImageContainer`: models such that
   + parametrized by types `Domain` and `Value`
   + Should have inner Iterators (so called built-in iterators)
   + Constructed from an instance of domain
   + Accessors/Mutator of image value given
      - Point
      - Domain::ConstIterator
      - Built-in Iterators

* `CSeparableImageContainer`: models such that
   + Refinement of `CImageContainer`
   + Contains built-in iterators on 1D slices of the Domain 

* `CTileImageContainer`: models such that
   + todo


# Image

* `CImage`: models such that
   + Proxy or Facade of a model of  `CImageContainer`
