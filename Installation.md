# 3DS

## Option 1 -> Using LumaFS & Update Cia

### `STEP 1`
1. Place the (GAME) romfs files into the /luma/titles/ on your SD card

| Version | TitleID |
| --- | --- |
| Medabee Ver. | 0004000000174E00 |
| Rokusho Ver. | 0004000000174F00 |

> Example

![image](https://user-images.githubusercontent.com/5616878/178846491-966d97d2-9c1b-4fa0-840b-47e77f8d95ad.png)


### `STEP 2`
> Update files need to be installed with the Update CIA

2. Decrypt then Extract Update.cia version 1.1
3. Place (UPDATE) romfs files into the extracted romfs.

>Example 

![image](https://user-images.githubusercontent.com/5616878/178848640-e9cf7e02-1e1a-4830-9f13-daf37bf1f425.png)

4. YES! Overwrite the files...
5. Repack folder back into CIA, then install update cia


### **`Important`**
**LumaFS will ONLY work for the BASE GAME files.**
**You must install the update to use the update files.**

Follow this [LumaFS Guide](https://gist.github.com/PixelSergey/5dbb4a9b90d290736353fa58e4fcbb42) if your having issues.
***

## Option 2 -> Game & Update Cias

> Repeat (STEP 2) but with base game.

1. Decrypt then Extract Medarot 9 & Update Cia
2. Replace files with in the romfs + exefs
3. Rebuild and install

### Update Reminder Fix
| Value | Number |
| --- | --- |
| Minor | 3 |
| Micro | 0 |

***

# Citra

1. Right click Medarot 9 "Open mods location"
> Example

![image](https://user-images.githubusercontent.com/5616878/179116597-83a0e167-8813-4f09-a23a-86afdc0faa81.png)

2. Drag and Drop BOTH romfs folders into the "mods location"
> Example

![image](https://user-images.githubusercontent.com/5616878/179116796-e766a31a-000e-4fc9-a9d8-8752df726c99.png)

3. You're DONE... make sure to also have the latest Medarot 9 Update version 1.1 installed.
