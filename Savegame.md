# Filename

File name for saved games uses the format 
```
DUNE[game major version][game minor version]S[slot number].SAV
```

Five versions of the game exist, with a specific saved game set of files for each:
| Version | Format | Release Date | Changes | Filename format |
| --- | --- | --- | --- | --- |
| v2.1 | Floppy | April 13, 1992| Initial release version | DUNE21Sx.SAV |
| v2.3 | Floppy | June 19, 1992 | Fixes and improvements unknown. | DUNE23Sx.SAV |
| v2.4 | Floppy | ? | Fixes and improvements unknown. | DUNE24Sx.SAV |
| v3.7 | PC-CD | June 22, 1993 | CD-ROM release, featuring footage from the David Lynch movie, voice-acting for all speaking roles, and highly improved, 3D-rendered travelling and location screens. | DUNE37Sx.SAV |
| v3.8 | PC-CD | 1995 | Re-released under the "Sold Out" budget brand. Fixes and improvements unknown. | DUNE38Sx.SAV |

File names are known to be the only way to know which version of the game is running.

Dune creates five slots for the game during installation:

| Filename | Type | Description |
| --- | --- | --- |
| DUNE21S0.SAV | Automatic | restarts at the beginning of the game |
| DUNE21S1.SAV | Manual | user save slot #1 |
| DUNE21S2.SAV | Manual | user save slot #2 |
| DUNE21S3.SAV | Automatic | last place visited by player |
| DUNE21S3.SAV | Automatic | last new sietch explored by player |

# SAV file format

## File decompression

SAV file format uses RLE compression. Compressed bytes are defined with 3 bytes: 
- `F7` marks the beginning
- Second byte is the number of occurences to uncompress
- Third byte is the value to recreate

Example: `F7 04 C4` must be decompressed to `C4C4C4C4`.

## Format descriptors

### Header

### Game state

### Locations

70 locations (palaces, forts and sietches) are defined in the file.

| Name | Size | Description |
| --- | --- | --- |
| Location prefix | 1 byte | |
| Location suffix | 1 byte | |
| *Unidentified* | 6 bytes | |
| Appearance | 1 byte | |
| Troop ID | 1 byte | |
| Status | 1 byte | |
| *Unidentified* | 5 bytes | |
| Spice field ID | 1 byte | |
| *Unidentified* | 1 byte | |
| Spice density | 1 byte | |
| *Unidentified* | 1 byte | |
| Harvesters | 1 byte | |
| Ornithopters | 1 byte | |
| Knives | 1 byte | |
| Guns | 1 byte | |
| Weirding modules | 1 byte | |
| Atomics | 1 byte | |
| Bulbs | 1 byte | |
| Water | 1 byte | |

### Troops
