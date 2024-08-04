<img width="640" alt="image" src="https://github.com/user-attachments/assets/750ab715-2736-4922-9d78-3da2edc01a32">

Paul's desert death animation relies on three different sprites, `DEATH1.HSQ`, `DEATH2.HSQ` and `DEATH3.HSQ`.
Animation definitions can be found at the end of `DEATH1.HSQ` after the frames and palette definitions. Like every animation, header contains:
- 0x0000 indicating the beginning of an animation
- 0x0308 representing representing the remaining bytes as an unsigned 16-bit integer 

Animations frames are a set of images to draw together, each represented by a set of three UInt16 LE for sprite index, X position, and Y position. Each frame ends with a 0xFFFF marker.

# File interpretation

- 🟨 = header
- 🟧 = animation size
- 🟦 = sprite index
- 🟩 = coordinates (X,Y)
- 🟪 = clear rectangle (X1,Y1,X2,Y2)

<img width="992" alt="image" src="https://github.com/user-attachments/assets/3a4c729d-382e-400b-b5ef-8767b2ef65f8">


