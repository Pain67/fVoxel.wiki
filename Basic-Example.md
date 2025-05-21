


`// Create an instance of the world`
`fVoxelWorld World;`

`// ---------------------------------------------------`
`// Set Up world`
`// Below properties can only be changed before initialisation (Happens in "CreateWorld()")`
`// (These are also the default values)`

`// Set the number of Voxels per chunk`
`World.SetChunkVoxelSize(33, 255, 33);`

`// Set the number of chunks per region`
`// Each region will be saved as a separate files - Larger region size = less files saved`
`// Also keep in mind that when a chunk is changed resulting in its data size changed`
`// the whole region header may need to be regenerated - Larger region size = slower to regenerate`
`World.SetRegionSize(16, 16);`

`// Number of Chunks that can be loaded at any one time`
`// When this many chunks is already loaded, any further request for new chunks will fails - return false`
`// In that case, some chunks needs to be unloaded before any new chunk can be spawned`
`World.SetWorldSize(32, 32);`

`// ---------------------------------------------------`

`// Sets the minimum log level, any log request with lesser priority will be ignored`
`// Possible values:`
`//F_LOG_SEV_DEBUG     1`
`//F_LOG_SEV_INFO      2`
`//F_LOG_SEV_WARNING   3`
`//F_LOG_SEV_ERROR     4`
`//F_LOG_SEV_UNDEFINED 255`
`World.SetMinimumLogLevel(0);`

`// Set the Texture size per voxel`
`// Used in GenerateChunkMesh() to calculte texture coordinates`
`World.SetTextureSteps(0.25F, 0.25F);`

`// Sets the size of each Voxel`
`// This will be used in GenerateChunkMesh()`
`World.SetVoxelSize(1.0F,1.0F,1.0F);`

`World.UseDefaultVoxelMesh();`

`// Creates the World`
`// Either it creates a new world and saves it in the specified location`
`// or loads a previously saved from from the specified location`
`World.CreateWorld("/path/to/save/location");`


