
# Concept

fVoxel work with the following structure:
* World > Region > Chunk > Voxel

Where:
* **World**: this is the main container.Consist of regions.
* **Regions**: Groups chunks together. Consist of a fixed number of chunks.
* **Chunks**: Main container for Voxels. Consists of a fixed number of Voxels.
* **Voxel**: An individual element. Can either exist or not.



## Requirements

To enable customization there are certain things the world needs to be provided with before it can be used:
* Mesh Definition
* Block Definition

**Mesh Definition**

The resulting mesh generated from chunks will consist of a combination of each "existing" Voxel's mesh. The individual voxels also consist of smaller meshes. These mesh definition needs to be set before any mesh generation otherwise the world will not be able to generate the requested mesh. This can be done by using the below function of the world:
    
```c++
SetVoxelMesh(std::vector<fProcMesh>)
```

The input vector is expected to have 7 element (otherwise an error logged and no change is made). The first 6 is for the 6 cardinal direction and the 7th one is for a mesh that "always" visible even if the Voxel is surrounded form all sides. Each of these can contain no mesh (0 vertices) resulting that a face in that direction will never be generated:

* 0 - Front - Z-
* 1 - Back - Z+
* 2 - Left - X+
* 3 - Right - X-
* 4 - Top - Y+
* 5 - Bottom - Y-
* 6 - Always Visible


***

**Blcok Definition**

Block definition can be set using the below function of the world:
```c++
SetVoxelList(std::vector<fVoxelBlock>)
```
This list will serve as a basis for the Voxels. To speed things up and save space when saving data. Only a single number per voxel is saved. That will be their index into this list or 2^32 (U_INT_MAX) indicating that the voxel is not exist.

There is currently no check in place to confirm that the VoxelList is the same when loading data as it was when when world was saved. This is left in place form now to make so to speak 'modding' available (you can change the voxels / voxel types) without regenerating the world.