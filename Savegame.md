# Saved games files

File name for saved games uses the format 
```
DUNE[game major version][game minor version]S[slot number].SAV
```

Dune manages 5 slots for the game:
- S0: restarts at the beginning (managed by game)
- S1: first save slot for player
- S2: second save slot for player
- S3: last place visited by player (managed by game)
- S4: last new sietch explored (managed by game)

Saved game names are known to be the only way to know which version of the game is running.

Five versions exist:
| Version | Format | Date |
| --- | --- | --- |
| v2.1 | Floppy | |
| v2.3 | Floppy | |
| v3.5 | PC-CD | |
| v3.7 | PC-CD | |