| Value (hex) | Value (dec) | Description |
| --- | --- | --- |
| 0x00 | 0 | game start, go meet with gurney |
| 0x01 | 1 | met gurney, talk to leto about stillsuits |
| 0x02 | 2 | talked to leto about stillsuits, go to carthag-tuek and talk to fremen about stillsuits |
| 0x03 | 3 | talked to fremen, go to tuono-tabr and talk to fremen |
| 0x04 | 4 | heard the stillsuit maker explain the suits at Tuono-Tuek; prospectors not yet recruited |
| 0x05 | 5 | recruited the prospectors (troop 3) at Carthag-Timin while at phase 0x04; talk to Duke Leto |
| 0x06 | 6 | talked to the duke; the retained ordinary floppy route advances to 0x08 |
| 0x07 | 7 | accepted by Jessica's door condition at 0x06–0x08; ordinary 0x06 → 0x07 route is unverified |
| 0x08 | 8 | found the comms room, talk to jessica in comms room |
| 0x0C | 12 | talked to jessica, talk to duncan |
| 0x0D | 13 | talked to duncan, go to tuono-tabr, talk to fremen and fly northeast to find tuono harg |
| 0x10 | 16 | discovered tuono hard and its harvesters, receive message from emperor |
| 0x11 | 17 | watched the first message from emperor, talk to duncan |
| 0x12 | 18 | talked to duncan, go to tuono tabr |
| 0x13 | 19 | talked to fremen in tuono tabr, go south-east |
| 0x14 | 20 | Harah accepts COME WITH ME at Tuono-Clam; talk to Jessica and visit the desert alone |
| 0x15 | 21 | got first vision, send spice to emperor, go to throne room, contact fremen telepathically |
| 0x16 | 22 | Jessica explains Paul's new powers after the first desert vision; talk to Leto |
| 0x18 | 24 | talked to leto, look for gurney |
| 0x1C | 28 | unlocked the new room, talk to gurney |
| 0x1D | 29 | talked to gurney, talk to leto |
| 0x20 | 32 | talked to leto, get thufir from comm room and disarm the trap |
| 0x24 | 36 | thufir disarms the trap, enter the armory and talk to thufir |
| 0x25 | 37 | after armory visit, talk to fremen in habanaya-timin |
| 0x26 | 38 | a qualifying chief reveals Stilgar; the chief's troop ID is divisible by four |
| 0x28 | 40 | talked to harah, find and join stilgar |
| 0x2C | 44 | joined with stilgar, talk to leto |
| 0x2D | 45 | talked with Leto and Jessica, deliver Gurney to a sietch |
| 0x2E | 46 | optional Thufir hint about Gurney's military-training role |
| 0x30 | 48 | got vision, watch message from baron harkonnen |
| 0x31 | 49 | saw the baron's message, talk to leto |
| 0x32 | 50 | talked to leto, talk to thufir |
| 0x34 | 52 | talked to thufir, talk to leto |
| 0x35 | 53 | talked to leto about his leaving, talk to duncan about villages |
| 0x38 | 56 | talked to duncan about villages, talk to stilgar |
| 0x39 | 57 | talked to stilgar about villages, talk to harah |
| 0x3A | 58 | talked to harah about villages, find village, talk to harah |
| 0x3C | 60 | a smuggler's event 8 sets this value; Harah's request to return home is the next step |
| 0x40 | 64 | left harah at tuono-timin, talk to stilgar |
| 0x44 | 68 | talked to stilgar, go to oxtyn-tabr and talk to and follow chani |
| 0x45 | 69 | talked to chani, go into the desert, talk to chani at night |
| 0x48 | 72 | kissed with Chani; the later 0x4C callback requires two additional troops recruited after this phase |
| 0x4C | 76 | saw vision that the duke's dead, return to palace and talk to jessica |
| 0x4D | 77 | talked to jessica, talk to thufir |
| 0x4E | 78 | talked to thufir about worms, talk to stilgar |
| 0x4F | 79 | talked to stilgar about worms, go to desert and ride a worm |
| 0x50 | 80 | rode a worm, talk to thufir |
| 0x51 | 81 | talked to thufir about worms, search palace with jessica |
| 0x54 | 84 | found the greenhouse, talk to chani in greenhouse |
| 0x55 | 85 | talked to chani about father, go to sihaya-tuek to meet liet kynes |
| 0x58 | 88 | met Liet Kynes; ecology is unlocked at this phase |
| 0x5C | 92 | discussed the bulb with Kynes in room 2; leave Chani to begin the illness timer |
| 0x5D | 93 | left Chani to cure the illness; the next callback waits for every affected troop to be cured |
| 0x60 | 96 | all affected troops are cured; the phase can change without seeing a vision |
| 0x64 | 100 | Chani is gone; her rescue dialogue, not fortress capture alone, advances the normal route |
| 0x68 | 104 | chani was rescued, attack the harkonnen palace and finish the game |
| 0x6C | 108 | reachable out of order; the phase callback adds no room or cutscene |
| 0xC8 | 200 | end of game |


## DOS floppy audit

The [source-audited DOS floppy phase flowchart (SVG)](Dune-game-phases-floppy.svg) lays out the ordinary route and its important conditions. It is specific to the floppy version; it does not prove that every possible phase and world-state combination is reachable in an uninterrupted playthrough.

The audit found two omitted values: `0x04`, set when troop 5 explains the stillsuits at Tuono-Tuek, and optional `0x2E`, a Thufir hint about Gurney's training role. Phase `0x05` follows recruiting troop 3, the prospectors, at Carthag-Timin while the story is at `0x04`; simply obtaining stillsuits does not set it.

### Route and state caveats

- Jessica's door condition accepts `0x06` through `0x08`, but the retained ordinary floppy route goes from `0x06` to `0x08`. The diagram leaves an ordinary route to `0x07` unverified.
- Gurney's first qualifying training response can advance the story from `0x64`–`0x67` to `0x68` before Chani is rescued. Her later rescue dialogue can then advance it to `0x6C`. Focused seeded checks cover this ordering; they are not evidence of a normal captured playthrough. The `0x6C` callback is empty, so it adds no room or cutscene.
- Story phase, final-attack stage, battle flag, troop jobs, and world-map state are separate pieces of game state. The phase byte alone is not a complete quest or reachability model.
- Ecology victory adds no extra story phase. “Endless play” is an alternate palace-battle resolution, not another phase. The floppy ecology route can capture the Harkonnen palace; the DOS CD vegetation routine skips both palaces, so that route does not carry over to CD.

The flowchart source is included with this wiki page as an editable SVG. Its trigger descriptions distinguish source-audited conditions from unverified or data-inferred routes. Raw game data and capture files are not included.
