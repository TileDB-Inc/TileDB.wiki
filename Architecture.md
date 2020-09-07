# Architecture

## API
[[images/API.png]]

The lowest-level public interface into the TileDB library is through the C API. The symbols from the C++ source are not exported. All other APIs wrap the C API, including the C++ API.

Both the C and C++ APIs are included in the core repository. All other APIs reside in their own repository. Everything in the core source (`tiledb/sm/*`) except for the `c_api` and `cpp_api` directories are inaccessible outside of the source itself.

C API: https://github.com/TileDB-Inc/TileDB/tree/dev/tiledb/sm/c_api  
C++ API: https://github.com/TileDB-Inc/TileDB/tree/dev/tiledb/sm/cpp_api  
Python API: https://github.com/TileDB-Inc/TileDB-Py  
R API: https://github.com/TileDB-Inc/TileDB-R  
Go API: https://github.com/TileDB-Inc/TileDB-Go

## Overview
[[images/overview.png]]

This is a broad but non-exhaustive ownership graph of the major classes within the TileDB core. 

**Array**: A single TileDB array.  
**ArraySchema**: Defines an array.  
**Attribute**: Defines a single attribut.  
**Domain**: Defines the array domain.  
**Dimension**: Defines a dimension within the array domain.  
**FragmentMetadata**:  
**RTree**:  
**Context**:  
**StorageManager**:  
**VFS**:  
**Posix**:  
**Win**:  
**S3**:  
**Azure**:  
**GCS**:  
**Consolidator**:  
**Query**:  
**Reader**:  
**SubarrayPartioner**:  
**Subarray**:  
**FilterPipeline**:  
**Tile**:  
**ChunkedBuffer**:  
**Write**:  

## Array
TODO: diagram in-memory representation of files

## Storage Manager

## IO Path

## Tile

## VFS