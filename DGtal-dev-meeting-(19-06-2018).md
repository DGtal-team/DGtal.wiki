# DGtal Day (19/06)



## Program

- David : Viewer Polyscope,

- Roadmap to rel 1.0

- Roland : `functors, lambda,... stdunction/..`

- Bertrand : `slides`

- Jaco: estimators



## Roadmap

1. **Documentation estimateurs 2D-3D et concept**

2. **Site web (Overview, gallery...). Hebergement site web**

3. Modèles discrétisation ? 

4. **Viewer3D**

5. Mesh voxelizer : option pour du *solid voxelization*

6. Plongement surfaces digitales (regularisation, projections...)

7. Image ? 

8. Modèles de partitions ?

9. **Simplification utilisateurs / factorisation (construction surfaces, estimateurs, ...)=> Getting Started**

10. `std::function` dans IO en enlevant CUnaryFunctor



```c_cpp
Vol vol = readVol();
DigitalSurface surf = vol->getSurface();


NormalPerFace normals= geom->getNormals( surf )
NormalPerFace normals= getNormals(surf,{method: II},{radius: 5});
  

```

Painful: Mpolynomial, DEC,... ---> enlever travis ?

