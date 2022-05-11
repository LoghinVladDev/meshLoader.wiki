# 3. Instances

In order to use the library, an instance has to be created. There is no global state for the library. All objects are created from instances.

## Instance Handle <a name="instanceHandle"></a>
Instances are represented by <strong> MeshLoader_Instance </strong> handles:
```c
MESH_LOADER_DEFINE_HANDLE ( MeshLoader_Instance )
```

## Instance Creation <a name="createInstance"></a>
To create an instance object, call: 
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

### Valid Usage (Implicit)
<ul>
  <li> <small> MLUID-MeshLoader_createInstance-pCreateInfo-parameter </small> <br/>
       pCreateInfo <strong>must</strong> be a valid pointer to a valid <a href="#instanceCreateInfo">MeshLoader_InstanceCreateInfo</a> structure
  </li>
  <li> <small> MLUID-MeshLoader_createInstance-pAllocationCallbacks-parameter </small> <br/>
       If pAllocationCallbacks is not <i>NULL</i>, pAllocationCallbacks <strong>must</strong> be a valid pointer to a valid <a href="">MeshLoader_AllocationCallbacks</a> structure
  </li>
  <li> <small> MLUID-MeshLoader_createInstance-pInstance-parameter </small> <br/>
       pInstance <strong>must</strong> be a valid pointer to a <a href="#instanceHanlde">MeshLoader_Instance</a> handle
  </li>
</ul>

### Return Codes
<a href="">Success</a>
<ul>
  <li> MeshLoader_Result_Success </li>
</ul>
<a href="">Failure</a>
<ul>
  <li> MeshLoader_Result_OutOfMemory </li>
  <li> MeshLoader_Result_MutexError </li>
</ul>

## Instance Create Info <a name="instanceCreateInfo"></a>
The <strong> MeshLoader_InstanceCreateInfo </strong> structure is defined as:
```c
typedef struct {
    MeshLoader_StructureType            structureType;
    void                        const * pNext;
    MeshLoader_InstanceCreateFlags      flags;
    MeshLoader_uint32                   maxWorkerThreadCount;
} MeshLoader_InstanceCreateInfo;
```
<ul>
  <li> structureType is the type of the structure. </li>
  <li> pNext is <i>NULL</i> or a pointer to a structure extending this structure. </li>
  <li> flags is reserved for future use. </li>
  <li> maxWorkerThreadCount is the maximum number of threads the Instance is allowed to use for <a href="">Worker</a> objects. If value is 0, the instance will use 1/4 of the maximum processor capable concurrent threads ( logical core count ) </li>
</ul>

### Valid Usage (Implicit)
<ul>
  <li> <small> MLUID-MeshLoader_InstanceCreateInfo-structureType </small> <br/>
       struuctureType <strong> must </strong> be <i>MeshLoader_StructureType_InstanceCreateInfo</i>
  </li>
  <li> <small> MLUID-MeshLoader_InstanceCreateInfo-pNext </small> <br/>
       pNext <strong> must </strong> be <i>NULL</i>
  </li>
  <li> <small> MLUID-MeshLoader_InstanceCreateInfo-flags </small> <br/>
       flags <strong> must </strong> be <i>0</i>
  </li>
</ul>