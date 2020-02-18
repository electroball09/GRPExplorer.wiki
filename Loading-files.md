Due to the way the bigfile works, loading any file has to be done in two stages:

1. Data loading
2. Initialization

The reason is this: every file has a list of references that need to be loaded in addition to the file (see: [[Anatomy of a File|Anatomy of a File]]), however, the reference list is included with the file data itself.  This means the only way to determine which files need to be loaded is by progressively loading each file and checking whether or not each reference in that file has been loaded already; there is no way to determine beforehand the exact list of files you need to load unless you pre-load every file in the bigfile and keep track of each file's references (which takes a prohibitive amount of time).

### Data loading
This stage loads the physical data from disk.  Then the file reference list (see: [[Anatomy of a File|Anatomy of a File]]) is used to determine which additional files need to be loaded in addition to this file.  The actual file payload is kept in memory for the next phase.

### Initialization
After every necessary file has been determined and loaded, then an initialization stage takes place.  This initializes every object that has been loaded, using the data payload as well as the file references.

### Example
Let's say you want to load a character model.  The procedure would look something like this:

1. Load the model file, including reference list and payload.
2. Using the reference list, load all necessary additional files (skeleton and material).
  2a. Every model has a [[material|Material File]] and every material has a set of textures and a shader, so those need to be recursively loaded as well
3. The model is then initialized, applying the skeleton and material to the model.