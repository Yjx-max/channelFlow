blockMesh

将constant/polyMesh/boundary下面的left和right改成wall
之后再snappyHexMesh -overwrite

snappyHexMesh之后将constant/polyMesh/boundary下面的left和right改成empty

并将0/cellLevel和0/pointLevel相应的left和right改成empty

topoSet创建cellZone

pimpleFoam > log.pimpleFoam 2>&1
