
typedef int32_t fInt;
typedef int64_t fLong;
typedef uint8_t fUChar;
typedef uint32_t fUInt;
typedef float fFloat;
typedef bool fBool;

**Function Pointers**

```c++
typedef void (*fLogCallback)(int,std::string,std::string);
typedef void* (*fMemoryAllocator)(size_t);
typedef void (*fMemoryDeAllocator)(void*);
```

* fLogCallback - Callback function for logging. if Not specified, log to std::out by default.
* fMemoryAllocator - Memory allocation function. if not specified, malloc() will be used by default.
* fMemoryDeAllocator - Memory De-allocation function. if not specified, free() will be used by default.

**Vector Types**

These types are mainly intended to group data together, to make it easier to store / return multiple values.

```c++
struct fVector3;
struct fVector2;
struct fVector2i;
struct fVector2ui;
struct fVector3i;
struct fVector3ui;
```

**Mesh Type**

```c++
struct fProcMesh;
```
This type used in mesh generation. It consists of 3 "std::vector" : Vertecies, Normals and UVs. Vertecies stored / Generated in groups of 3 (resulting that triangle count will be Vertecies.size() / 3). This is the type that will be returned from GenerateChunkMesh().


**Voxel Types**

```c++
struct fVoxelBlock;
struct fVoxelLocalPos;
struct fVoxelGlobalPos;
```

* fVoxelBlock - Stores information about a single Voxel. Currently only UID, Displayname, Texture and Flags stored but only 'Texture' used internally for mesh generation.
* fVoxelLocalPos - Stores the Local position of a Voxel (compared to its chunk) - Chunk X,Y and Voxel X,Y,Z
* fVoxelGlobalPos - Stores the Global Position of a Voxel - X,Y,Z 