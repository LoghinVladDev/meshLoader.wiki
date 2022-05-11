In order to use the library, an instance has to be created. There is no global state for the library. All objects are created from instances.

Instances are represented by MeshLoader_Instance handles:
```c
MESH_LOADER_DEFINE_HANDLE ( MeshLoader_Instance )
```

<a name="createInstanceFunction">To create an instance object, call:</a>
```c
MeshLoader_Result MeshLoader_createInstance (
        MeshLoader_InstanceCreateInfo   const * pCreateInfo,
        MeshLoader_AllocationCallbacks  const * pAllocationCallbacks,
        MeshLoader_Instance                   * pInstance
);
```
<ul>
  <li> pCreateInfo is a pointer to a <a href="#InstanceCreateInfo">MeshLoader_InstanceCreateInfo</a></li>
</ul>

<a name="InstanceCreateInfo"></a>