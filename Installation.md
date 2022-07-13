# Option 1 -> Using LumaFS & Update Cia

### STEP 1
1. Place the (GAME) romfs files into the /luma/titles/ on your SD card

| Version | TitleID |
| --- | --- |
| Medabee Ver. | 0004000000174E00 |
| Rokusho Ver. | 0004000000174F00 |

> Example

![image](https://user-images.githubusercontent.com/5616878/178846491-966d97d2-9c1b-4fa0-840b-47e77f8d95ad.png)


### STEP 2
> Update files need to be installed with the Update CIA

2. Decrypt then Extract Update.cia version 1.1
3. Place (UPDATE) romfs files into the extracted romfs.
4. YES! Overwrite the files...

>Example 

![image](https://user-images.githubusercontent.com/5616878/178847129-c89d8dee-b8e2-4eaa-a927-18f21ee1493c.png)

4. Repack folder back into CIA, then install update cia


> NOTE:
**LumaFS will ONLY work for the BASE GAME files.**

**YOU MUST INSTALL CIA WITH UPDATE ROMFS.**

Follow this [LumaFS Guide](https://gist.github.com/PixelSergey/5dbb4a9b90d290736353fa58e4fcbb42) if your having issues.
---


# Option 2 -> Game & Update Cia

1. Decrypt then Extract Medarot 9 & Update Cia
2. Replace files with in the romfs + exefs
3. Rebuild and install

# Update Reminder Fix
| Value | Number |
| --- | --- |
| Minor | 3 |
| Micro | 0 |