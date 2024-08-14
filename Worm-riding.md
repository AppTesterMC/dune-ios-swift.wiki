Worm riding animation relies on several sprites : 
- `SKY.HSQ` is responsible for the sky and define the background palette
- `DUNES.HSQ` is used for scrolling dunes and give a motion effect
- `VER.HSQ` contains sprites for the worm ride (series of rings that give worm depth)

Animations are stored separately in `VERBIN.HSQ`.
First 88 bytes are designed for an animation not identified yet.

Then 39 image groups are defined, each group containing series of 3 bytes (sprite index, x, y) and terminated with a 0x0 byte, to the exception of the last group.

Finally, animations definitions are composed of indexes to image groups. Indexes start at 2 in the file, so make sure to substract 2 for each image group index. Each animation if terminated with a 0xFF byte.



## File interpretation

🟧 = animation size
🟦 = sprite index
🟩 = coordinates (X,Y)

<img width="992" alt="image" src="https://github.com/user-attachments/assets/136b0481-e7d1-4cc3-a2a5-971165129eff">
