In Yeti, every file has a type.  This type tells the engine how to load the data that file contains.  The full list of types mined from the game binary can be seen here [Type List](https://github.com/electroball09/GRPExplorer/blob/master/GRPExplorerLib/BigFile/YetiFileType.cs#L9).

In Yeti, loading files of a specific type is achieved through a "load callback."  This callback runs on files of a specific type after it has been loaded from the disk.  (See: [[Loading files]])

There is a distinction between an "object" and a "file" here;  a file is the physical bytes on disk including a list of references to other files ([[Anatomy of a File]]) and a data payload.  The file is loaded from the disk and initialized to be an object in memory.

In GRPExplorer, a file is called a `YetiObject`.  Every `YetiObject` has a `YetiObjectArchetype` which is an "object" in Yeti.  The principle is essentially the same, just a different nomenclature.

| Yeti | GRPExplorer |
| --- | --- |
| File | YetiObject |
| Object | YetiObjectArchetype |

All Yeti object types that have a GRPExplorer equivalent can be found [here](https://github.com/electroball09/GRPExplorer/tree/master/GRPExplorerLib/YetiObjects).

These are the wiki pages for every reversed archetype so far: 
 * [[World]] 
 * [[Game Object]]
 * [[Material]]
 * [[Mesh]]
 * [[Texture]]
 * [[Data Table]]
 * [[Curve]]