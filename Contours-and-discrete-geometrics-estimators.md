- GridCurve<KSpace> : describes a 4-connected oriented interpixel curve, closed or open.
  For instance, the topological boundary of a simply connected digital shape is a closed GridCurve. 
  This object provides several ranges, each of them are Sequences:
  - PointsRange, CodesRange, LinelsRange, ArrowsRange: 
    - inner type = ConstIterator 
    - begin() const: ConstIterator 
    - end() const: ConstIterator
  - PointsRange: the ConstIterator is a model of CConstIteratorOnPoint<KSpace::Space>
    It returns the successive coordinates (KSpace::Space::Point) of the pointels of the grid curve 
    (even the last when the curve is open).
  - CodesRange: the ConstIterator is a model of CConstIteratorOnCode
    It returns the successive chaincodes (unsigned int in 0-3) of the linels of the grid curve
  - LinelsRange: the ConstIterator is a model of CConstIteratorOnLinel<KSpace>
    It returns the successive linels (KSpace::SCell) of the grid curve.
  - ArrowsRange: the ConstIterator is a model of CConstIteratorOnArrow<KSpace::Space>
    It returns the successive arrows corresponding to linels as a
    std::pair<KSpace::Space::Point,KSpace::Space::Vector> 
    where the point describes the coordinates of the pointel and the vector stands for the displacement.
