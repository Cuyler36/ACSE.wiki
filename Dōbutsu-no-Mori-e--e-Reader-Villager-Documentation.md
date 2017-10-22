In Dōbutsu no Mori e+, you are able to invite villagers to your town via e-Reader cards. Sixty new villagers and eighteen new islanders added. They are only available through scanning the e-Reader cards. When they are loaded, the game adds their entire data to your save file in a Yaz0 encoded form, along with some extra texture data after. The file structure looks like this:

| Offset | Size | Description |
| ------------- | ------------- | ------------- |
| 0x0 | 0x4 | Custom Villager Index (1 = 0xE0EC, 2 = 0xE0ED, ...) |
| 0x4 | 0x5CE  | Yaz0 Encoded Section of the file (contains villager Personal ID & Texture Data) |
| 0x5D2 | 0x170? | Uncompressed Texture Data |