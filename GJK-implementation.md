## Basic use cases

Given two sets of points in nd (possibly lifted from a 2d space): 
  1. separation problem: are they linearly separable ?
  2. distance problem: they are separable, but how far they are from each other ?

## Sketch of the algorithm 

Let X1 and X2, two sets of points in nd, of size m1 and m2. The set difference is denoted by X = X1 - X2.
Then: dist(X1, X2) = dist(X,o), where o is the origin. X1 and X2 are separable iff dist(X,o) > 0. 
To check if dist(X,o) > 0, the idea is to generate a sequence of polytope Vk contained in conv(X) (having at most n+1 affinely independent points), such that dist(Vk,o) converges towards (and reaches) dist(X,o): 

### for problem 1.

  1. k = 0, Vk has v vertices, which are points of X (1 <= v <= n+1).
  2. if conv(Vk) contains o, then return '<= 0', else go to 3.
  3. find V'k in Vk, the closest polytope to o (of at most n affinely independent points) and p in V'k, the closest point to o. 
  4. set m to farthest_X( normal( V'k ) ).
  5. if m belongs to V'k, then return 'dist(p,o)', else set Vk+1 to V'k U m, k++, go to 2.

NB: in 4., farthest_X( normal( V'k ) ) returns one of the points in X, which are the farthest along the direction normal to V'k and towards o. Note that this can be computed in O(m1+m2) from points of X1 and X2 by determinant computations (or even determinant sign evaluations).  

NB: 2. (resp. 3.) requires the computation of the projection of o onto Vk (resp. V'k). This is computed by solving a linear system ( p.M = 0, where matrix M, which is given by V'k, may be of size (n+1)x(n+1) ) 

**required operations**

- determinant computation (or determinant signs computation) for 4. 
- linear system solver for 2. and 3.

**problem**

- numerical errors due to the computation of the projection in 2. and 3.  

### for problem 2.

  1. k = 0, Vk has v vertices, which are points of X (1 <= v <= n+1).
  2. if conv(Vk) contains o, then return 'not separable', else go to 3.
  3. find V'k in Vk, which must be the closest polytope to o (of at most n affinely independent points).
  4. set m to farthest_X( normal( V'k ) ).
  5. if m belongs to V'k, then return 'separable', else set Vk+1 to V'k U m, k++, go to 2.

NB: Most difficult tasks are 2. and 3. 
- Since Vk (resp. V'k) may have less than n+1 (resp. n) vertices, 2. cannot be done with a simple orientation predicate. For instance, when n = 3 and v = 2, Vk is a segment in a 3d space. How to decide whether o belongs to this segment or not?
- Finding the closest polytope to o can be performed by applying recursively the whole algorithm for X = Vk. 

**required operations**

- determinant computation (or determinant signs computation) for 3. and 4. 

**problem**

No good solution for 2. up to now 

## on-line version

