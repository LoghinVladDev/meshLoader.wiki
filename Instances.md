In order to use the library, an instance has to be created. There is no global state for the library. All objects are created from instances.

<a name="instanceHandle"> Instances are represented by MeshLoader_Instance handles: </a>
```c
MESH_LOADER_DEFINE_HANDLE ( MeshLoader_Instance )
```

<a name="createInstance"> To create an instance object, call: </a>
```c
MeshLoader_Result MeshLoader_createInstance (
        MeshLoader_InstanceCreateInfo   const * pCreateInfo,
        MeshLoader_AllocationCallbacks  const * pAllocationCallbacks,
        MeshLoader_Instance                   * pInstance
);
```
<ul>
  <li> pCreateInfo is a pointer to a <a href="#instanceCreateInfo">MeshLoader_InstanceCreateInfo</a> structure controlling the creation of the instance</li>
  <li> pAllocationCallbacks controls memory allocation as described in the <a href="">Memory Allocation</a> chapter. </li>
  <li> pInstance points to a <a href="#instanceHandle">MeshLoader_Instance</a> handle in which the resulting instance is returned. </li>
</ul>

<a name="instanceCreateInfo"></a>