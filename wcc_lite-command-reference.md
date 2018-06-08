## analyze

> Analyze game and engine data and output cook lists

**Usage:**  
  - analyze <name> -out <absolutepath> [optional params]  

Avaiable analyzers:  
  - world - Analyzes (hierarchicly) the world files  
  - r4res - Analyze resources from the R4 game  
  - r4items - Analyze items from the R4 game  
  - r4game - Analyze game resource from the R4 game definition file (but not worlds)  
  - r4common - Analyze game common resources  
  - r4gui - Analyze related to R4 gui  
  - r4startup - Analyze game & engine startup resources  
  - r4dlc - Analyze DLC directory from the R4 game  
***
## splitcache

> Split cache file into multiple files

**Usage:**
  - splitcache <type> -file=<file> -db=<cook.db> -outdir=<path>
Options:
  - <type> - what kind of cache you want to split (physics, texture, etc)
  - -file=<file> - input cache file
  - -db=<cook.db> - path to the cook.db file to use as a reference
  - -outdir=<path> - where to place output caches
  - -strip - remove data from non cooked files
  - -fallback=<name> - use custom fallback chunk name
***
## reportchunks

> Reports file usage and chunk distribution of a given cook database.

**Usage:**
  - reportchunks -db=<filepath> -out=<filepath> <options>

Options:
  - -showall         - Outputs exhaustive report (default).
  - -showsumary      - Outputs global statistics.
  - -showextensions  - Outputs extension/chunk statistics.
  - -showfilechunks  - Outputs file/chunk statistics (slow!).
  - -showchunkfiles  - Outputs the list of files in each chunk (slow!).
***
## dumpbundleinfo 

> Dumps info for bundled files.

**Usage:**
  - dumpbundleinfo -indir=<path> -outpath=<path>
  - -indir=<path>    - Directory with the bundles (recursive).
  - -infile=<path>   - Absolute path to input bundle (multiple can be specified).
  - -outfile=<path>  - Absolute path to output text file.
***
## dumpscripts

> Dump data from compiled scripts

**Usage:**
  - dumpscripts -file=<scriptfile.redscripts> -out=<outputfile.txt>

Exclusive options:  
  - -file=<scriptfile.redscripts>    - Input file (compiled script binary)
  - -out=<outputfile.txt>            - Output report file

***
## export

> Export single assets from the engine

 **Usage:**
   export -depot=<local|absolutepath> -file=<relativepath> -out=<absoluteoutputpath>

- Params:  
  - -depot=local          - Use local depot (r4data)
  - -depot=absolutepath   - Use depot at given directory
  - -file=relativepath    - Local (depot) path for the file to export
  - -out=absolutepath     - Output absolute path for the exported file
  - -fbx=fbxversion	   - (Optional) Specify output FBX version - 2016, 2013, 2011, 2010, 2009
 
- Supported resource types and formats:
  - w2mesh (Mesh) exportable into 5 file format(s):
    - fbx: Autodesk fbx 2016
    - fbx: Autodesk fbx 2013
    - fbx: Autodesk fbx 2011
    - fbx: Autodesk fbx 2010
    - fbx: Autodesk fbx 2009
  - xbm (2D Texture) exportable into 5 file format(s):
    - dds: DirectDraw Surface
    - bmp: Windows Bitmap
    - jpg: Joint Photographics Experts Group
    - tga: Truevision Targa
    - png: Portable Network Graphics 

***
## gluefiles

  > Glues files into optimal files

  **NO INFO**

***
## gluefilesdlc

  > Glues files into optimal files
  
  **NO INFO**  

***
## import

  > Import assets into the engine

 **Usage:**
  - import -depot=<local|absolutepath> -file=<inputfile> -out=<outputfile>

- Params:
  - -depot=local				- Use local depot (r4data)
  - -depot=absolutepath		- Use depot at given directory
  - -file=inputfile			- Absolute path to file to import
  - -out=outputfile			- Relative (depot) path for the output file
  - -texturegroup=nameofgroup	- (Optional) Name of texture group when importing texture

- Supported texture group names:
  - BillboardAtlas
  - CharacterDiffuse
  - CharacterDiffuseWithAlpha
  - CharacterEmissive
  - CharacterNormal
  - CharacterNormalHQ
  - CharacterNormalmapGloss
  - Default
  - DetailNormalMap
  - DiffuseNoMips
  - Flares
  - FoliageDiffuse
  - Font
  - GUIWithAlpha
  - GUIWithoutAlpha
  - HeadDiffuse
  - HeadDiffuseWithAlpha
  - HeadEmissive
  - HeadNormal
  - HeadNormalHQ
  - MimicDecalsNormal
  - NormalmapGloss
  - NormalsNoMips
  - Particles
  - ParticlesWithoutAlpha
  - PostFxMap
  - QualityColor
  - QualityOneChannel
  - QualityTwoChannels
  - SpecialQuestDiffuse
  - SpecialQuestNormal
  - SystemNoMips
  - TerrainDiffuse
  - TerrainNormal
  - WorldDiffuse
  - WorldDiffuseWithAlpha
  - WorldEmissive
  - WorldNormal
  - WorldNormalHQ
  - WorldSpecular

- Supported resource types and formats:
  - xbm (2D Texture) importable from 5 file format(s):
    - dds: DirectDraw Surface
    - bmp: Windows Bitmap
    - jpg: Joint Photographics Experts Group
    - tga: Truevision Targa
    - png: Portable Network Graphics
  - w2mesh (Mesh) importable from 2 file format(s):
    - re: Red Engine File
    - fbx: Autodesk FBX

***
## loadtest

  > Attempts to load all resources to check for errors.

***
## validate

  > Validate resources

**Usage:**
  - validate [-db=<cook.db file> -file=<filename> -all] -outdir=<dir>

- Exclusive options:
  - -db=<cook.db>      - Validate files from given cook
  - -file=<filename>   - Validate single file
  - -all               - Validate all files in depot (not recommended)

***
## get_txts

  > Save Dialog Lines

**Usage:**
  - get_txts [-db=<cook.db file>] -outdir=<dir> [-lang=<string>]
- Exclusive options:
  - -db=<cook.db>      - Validate files from given cook

***
## dumpfile

  > Dump file content (objects)

**Usage:**
   - dumpfile -file=<path> -dir=<path> -out=<output dir or file>
- Parameters:
  - -dir=<dir>     - dump the whole directory (recursive)
  - -file=<file>   - depot path to the file
  - -out=<file>    - absolute path to the output file
  - -exclude=<ext> - exclude given file extensions

***
## optimizecollisioncache

  > Optimize (resort) collision cache

**Usage:**
 - optimizecollisioncache -file=<path> -out=<path>

***
## patch

  > Generalized commandlet for creating differential patches for specified type of content.

**Usage:**
  - patch <contenttype> -base=path -current=path|-mod=path [-name=packagename] -outdir=path
- Content types:
  - "bundles" MODS + PATCH
  - "shaders" PATCH ONLY
  - "staticshaders" PATCH ONLY
  - "furshaders" PATCH ONLY
  - "speeches" PATCH ONLY
  - "strings" PATCH ONLY
  - "physics" PATCH ONLY
  - "sounds" PATCH ONLY
  - "specialcases" PATCH ONLY
  - "textures" MODS + PATCH
- Required parameters:
  - -base=path     - Path to the base build (GoldMaster)
  - -current=path  - (pro) Path to the current build (latest cook)
  - -mod=path      - Path to the cooked mod directory
  - -path=path     - Output directory where the patched content will be dumped.
  - -name=name     - Output using custom directory name.
> Note: you can use -mod OR -current params

***
## r4characters

  > Extracts a list of character templates from cook.db

**Usage:**
  - r4characters -db=<path to cook.db> -out=<output seed file>

***
## r4charactersdlc

  > Extracts a list of character templates from cook.db

  **Usage:**
  - r4characters -db=<path to cook.db> -out=<output seed file>

***
## unbundle

  > Unbundle the files

  **Usage:**
  - unbundle -dir=<path> -outdir=<path>
- Parameters:
  - -dir=<dir>     - directory with the bundles (recursive)
  - -outdir=<dir>  - absolute path to output directory
  - -json=<path>   - optional bundles.json dump (for repacking)

***
## dumpcharset

  > Dumps the charset used in a given strings file (*.w3strings).

**Usage:**
  - dumpcharset -instringsfile=<filepath> -outcharsetfile=<filepath> [options]
    - -instringsfile     - Path to the input strings file.
    - -outcharsetfile    - Path to the out charset file (if not given, default is used).
- Options:
  - -outentriesfile=<filepath>  - Dumps all string entries into filepath. Only in single file mode.
  - -directory=<filepath>       - Path to base directory for recursive dump. Used with targetlanguage.
  - -language=<language>        - Target language for recursive dump. Used with targetlanguage.

***
## uncook

  > Uncooks resources from a given bundle set.

**Usage:**
  - uncook -indir=<dirpath> -outdir=<dirpath> [options]
    - -indir    - Path to the bundled directory.
    - -outdir   - Path to the unbundled directory.
- Options:
  - -infile=<filepath>     - Path to bundle file.
  - -skiperrors            - Upon failure, skips to the next file.
  - -targetdir=<dirpath>   - Relative inner path to be extracted.
  - -targetfile=<filepath> - Relative inner file path to be extracted.
  - -unbundleonly          - Unbundles data without uncooking it.
  - -uncookonly            - Assumes data in unbundledir is unbundled already.
  - -uncookext=<...>       - Comma delineated list of file extensions to uncook. If options missing will uncook all av
  - -imgfmt=<imgopt>       - Image format for XBM files. Choose one of bmp, png, jpg, or tga. Default is tga.
  - -dumpswf               - Dump redswf files out.

***
## venc

  > Create USMs

***
## WorldSceneDependencyInfoFiles

  > Creates the .dep files
  > Creates the .dep files needed for the database creation used by the Database Viewer.

***
## buildcache

  > Build data cache from cooked assets

**Usage:**
  - buildcache <builder> -db <database> -out <absolutepath> [optional params]
- Avaiable cache builders:
  - physics - Compile collision data for physics
  - shaders - Compile shaders for used materials
  - textures - Compressed textures
- Additional options:
  - -modulo=N      - Process every Nth file
  - -offset=X      - Initial offset for processing (use only with -modulo)
  - -db=<path>     - Path to cook.db
  - -out=<path>    - Path to output cache file

***
## metadatastore

  > Generates a metadata.store file for the specified directory

***
## dependencies

  > Build dependency cache file

**Usage:**
  - dependencies -out=<filepath> -report=<dir> [-db=<filepath>]
- Arguments:
  - out=<filepath>     - Save dependency cache to file
  - report=<dir>       - Generate dependency report in given directory
  - db=<filepath>      - Use dependencies in cook.db file instead of full depot

***
## exportbundles

  > Build final bundle lists

**Usage:**
  - exportbundles -db=[cookerdb] -seed=[seedfiles] -spatial=[seedfiles] -out=[outputfile]
- Params:
  - -db=<cookerdb>       - Cooker data base file
  - -seed=<seedfiles>    - Initial list of seed files
  - -spatial=<seedfiles> - Additional list of seed files that represent spatial configuration (they override the existing bundles)
  - -out=<outputfile>    - Absolute path to the final output file (JSON bundle list)
  - -split=<splitfile>	 - Split bundles into chunks using given split file
  - -extrafast           - Use fast compression for bunles (much faster, larged output bundles)

***
## filever

  > Check file versions

**Usage:** 
  - filever [-ext=extensionlist] [-file=file] [-min=version] [-verbose] [-histogram]
- Optional parameters:
  - -ext - Check only files with give extensions
  - -file - Check only given files
  - -min - Treat any file with version lower than given number as error
  - -verbose - Print all invalid files
  - -histogram - Print version histogram

***
## cook

  > Cook file lists, generate cooked data and bundle files for packing

**Usage:**
  - cook <options>
- Platform:
  - null	- Dummy cooker output (only cook.db)
  - resave - Resave assets (no cooking, PC only)
  - pc		- 64-bit PC
  - ps4	- PlayStation 4
  - xb1	- XBoxOne
- Options:
  - -platform=<name>    - Select target platform (required)
  - -outdir=<path>      - Sepcify output directory (required)
  - -seed=<path>        - Input seed file (required)
  - -file=<path>        - Manual depot file for cooking
  - -noerrors           - Allow cooking errors
  - -noasserts          - Allow asserts
  - -silent             - No output
  - -ignore=<file>      - Ignore files with given extension
  - -stringids=<file>   - Capture and save all cooked string ID's
  - -stringkeys=<file>  - Capture and save all cooked string key's
  - -excludedir=<path>  - Don't cook resources from one directory
  - -trimdir=<path>     - Cook resources only from one directory
  - -trimedfiles=<file> - List of trimmed files from cook
  - -additionalDB=<file>- Cook.db file to check if it containes trimmed files

***
## questlayoutdump

  > Saves quest layout for use in external QuestDebugger.

**Use: **
 - wcc questlayoutdump -quest quest_path -out dump_path

***
## pack

  > Packs file from given directory into a bundle

**Usage:**
  - pack -dir=<directory> -outdir=<mod.bundle> [-compression=LZ4|LZ4HC|ZLIB]
  - -dir = Input directory to pack
  - -outdir = Output directory with bundles (note: bundles bigger than 4GB are split)
  - -compression = Compression type to use (default: LZ4HC)

***
## resourceusage

  > Export spatial resource usage information from a given world

**Usage:**
  - resourceusage -world=<worldfilepath> -out=<outfile> [options]
- Options:
  - -world=<path>	   - Specifies path to the world file (required)
  - -out=<path>        - Sepcifies path to the output file (required)
  - -noerrors          - Allow cooking errors
  - -noasserts         - Allow asserts
  - -silent            - No output

***
## cooksubs

  > Don't ask

**Use: **
> wcc cooksubs font_path subtitles_path
> subtitles_path needs to be ucs-2 little endian because of our engine
> the output file is utf8...

***
## cooksounds

  > No operation

**Use:**
> wcc cooksounds output_dir sound_resource_dir platforms

***
## split

  > Split the files into content buckets

- Required usage:
  - split -db=<cook.db> [-seed=<seedfile.seed>]* -out=<path>
- Arguments:
  - -db=<cook.db>			- Path to the cook.db file
  - -seed=<seedfile.seed>   - Path to the a seed file (multiple files supported)
  - -out=<path>				- Output file name
  - -fallback=<name>		- Specify custom fallback chunk for unassigned resources

***
## package

  > Packs a world directories into a single dzip for faster loading and deployment on consoles.

 > Creates streaming installer data for use by the game.
 > Supported cooking platforms: PS4.
 > Use: wcc package (ps4|orbis) app [ps4 app options]
  - ps4 app options:
    - -t=<path>   | --tempdir=<path>             -- temp directory. Optional
    - -i=<path>   | --indir=<path>               -- absolute path to final deliverable. E.g., z:\Build_109641Change_652889\PS4
    - -o=<path>   | --outdir=<path>              -- absolute path where to create gp4, pkg and iso
    - -l=<path>   | --langdir=<path>             -- absolute path to the language definitions. E.g., z:\dev\PublisherSpecific\R4\InternalDevelopment\PS4\language | --langs=[language list]>     -- comma separated list of game languages to support. E.g., en,pl | --dftlang=[language]          -- default game langauge. Must also be listed in the languages option. E.g., en

***
## splitstrings

  > Splits strings and speech files for a given language based on JSON descriptor.

**Usage:**
  - splitstrings [-dlc] -splitfile=<filepath> -idsfile=<filepath> -keysfile=<filepath> -indir=<dirpath> -outdir=<dirpath> <options>
    - -dlc           - Run in the DLC mode (no per-chunk splitting)
    - -splitfile     - Path to the split file (mapping resources to chunks, not required in DLC mode).
    - -idsfile       - Path to the ids file (mapping resources to string ID's).
    - -keysfile      - Path to the keys file [optional](mapping resources to string Key's).
    - -indir         - Path to the directory where the language files reside.
    - -outdir        - Path to the directory where the split files will reside.
- Options:
  - -dostrings       - Split strings only (everything is done by default).
  - -dospeech        - Split speech only (everything is done by default).
  - -language <lg>   - Add language <lg> to the splitting plan (default is 'en').
  - -platform <pf>   - Add platform <pf> to the splitting plan (default is 'pc').
  - -allincontent0   - Merges all chunks into content0 (debug option).
  - -allinsamefolder - Outputs all files in the same folder (debug option).

***
## swfdump

  > Dump SWF stuff  
  > Dumps SWF resources. Use wcc swfdump [out directory]

***
## swfimport

  > Bulk import resources preserving directory structure  
  > Imports resources. Use wcc import [option1 value1 [option2 value2 [...]]]
- Options:
  - fromAbsPath -- absolute path to scan inside
  - toDepotPath -- depot path to import to

***
## resave

  > Resaves resources and optionally submits the changes into P4.

**Usage:**
  - resave -tmpdir=<dirpath> [options]
    - -tmpdir                - Absolute path to temporary folder.
- Options:
  - -path=<dirpath>        - Base directory path to scan (full depot resave if not specified).
  - -ext=<ext1,ext2,...>   - Comma-separated list of extensions to scan for (full resave if not specified).
  - -nosourcecontrol       - Disables version control (local resave).
  - -ignorefileversion     - Resave even if files are latest version.
  - -forcestreamingsetup   - Force reset and setup of streaming in world and layers (dangerous!).
  - -cl=<number>           - Add resaved files into the given changelist (when enabled).
  - -submitwhenfinished    - Enables CL submit when finished (disabled by default).
  - -discardunchangeddata  - Discards files for which data has not changed (disabled by default, potentially slow).
  - -customresave          - Resaves only the given list of files.
- Version control options:
   - -p4user=username           -- username for Perforce
   - -p4client=client           -- client (workspace) for Perforce
   - -p4host=host               -- hostname for Perforce
   - -p4password=password       -- password for Perforce
   - -p4port=port               -- port for Perforce

***
## cookmaterials

  > Cooks materials  
  > Use:   
  > wcc cookmaterials PLATFORM (-static) (-fastfx) (-allmaterials) (-material=[path]) (-resaveCRC) (-fur[=paths])  
  > here should be the description of all the parameters..  
  > ..meanwhile you can go and ask the engine team  

***
## cookocclusion

  > Generate occlusion for given worlds

**Use:**
> wcc cookocclusion -world=pathToWorldFileN [-smallesOccluder=..] [-smallestHole=..] [-tileSize=..] [-xMin=..] [-xMax=..] [-yMin=..] [-yMax=..]

***
## calculateRuntimeOcclusionMemory

  > Calculate required memory for runtime occlusion data for the level
  **Use:**
  > wcc calculateRuntimeOcclusionMemory [-density=..] -world=pathToWorldFile

***
## findDuplicates

  > Find duplicate geometry for the level
   **Use:**
  > wcc findDuplicates -world=pathToWorldFile [-output=file]
***
## pathlib

  > Generate navigation data for given world
  **Use:**
  > wcc pathlib rootSearchDir filePattern

***
## cookstrings

  > Cooks strings and speech database, given a list of languages and platforms.

  **Usage:**
- cookstrings <out_dir> <source_dir> <db_string_view> -languages=<langs> -platforms=<plats> <options>
  - out_dir        - Path to the directory where the caches will be stored.
  - source_dir     - Path to the base directory where speech data resides.
  - db_string_view - SQL query.
  - languages      - List of languages to cook.
  - platforms      - List of platforms to cook for.
- Options:
  - -skipspeech      - Cooks only strings.

***
## testcollisioncache

  > Test asynchrnous collision cache access
  **Usage:**
  > testcollisioncache -file=<file.cache>

***
## cookertest

  > Test of wcc  
  > Simply tests wcc.

***
## testmem

  > Test memory framework, streaming, GC and resource management stability

**Usage:**
  - testmem [params]
- Params:
  - -world     Path to the w2w file to load
  - -numiter   Number of test iterations
  - -numpoints Number of test points
  - -extents   Extents (around origin) to test

***
## voconvert

  > Convert voiceover files from .wav to .ogg
  **Use:**
  > wcc voconvert wwise_bin_dir voiceivers_source_dir platform languages (pc en ...)
***
