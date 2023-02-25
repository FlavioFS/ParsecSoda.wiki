# How do I create custom sound effects?
If you want custom SFX, then...

## From v1.2.4 and on
The folder has moved to **%APPDATA%/ParsecSoda/sfx** from *./sfx/custom*  
(no "custom" anymore and now independent from the Soda executable folder).

## Before v1.2.4
![SFX image](https://i.postimg.cc/rprVjLFW/sfx.png)
  1. Go to your build folder and create a sub-folder named *custom* (for instance, *x64/Release/sfx/custom*).  
  2. In that folder, put all of your custom sound effects in \*.wav format.  
  3. Copy the file [_sfx-sample.json](https://github.com/FlavioFS/ParsecSoda/blob/master/ParsecSoda/sfx/_sfx-sample.json) to that folder and rename it to **_sfx.json**.  
  4. Open the file and list all of the sound effects you want to use and fill all key fields.  
  5. The sound list will be loaded next time you start ParsecSoda (no need to rebuild the application).

## _sfx.json keys explained:
| Key | What it does |
| :------- | :----- |
| tag | SFX command will use this to identify what sound to play (e.g.: !sfx tag). |
| cooldown | A timer in seconds that prevents spam. This number should be at least larger than the sound duration, as making it shorter may ocasionally crash the app if the users spam the SFX command. |
| path | The sound file location, this must match exactly the sound file name. |

### [Download link](https://mega.nz/file/MJwGEAAQ#C6MUO7ZT0Dz9PqYAOIN7b7JTrjXFVJGxNzL9P64F7KE)
As alternative, I'll leave a download link to the SFX folder I currently use, with everything included so you just need to extract the 7z contents to the *sfx/custom* folder.