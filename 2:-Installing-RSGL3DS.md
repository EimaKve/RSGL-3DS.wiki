### _**2 notes before starting:**_

1. If you already completed [the guide from the README.md](https://github.com/RSGL-Org/RSGL-3DS#guide-on-downloading-the-library), you can skip this page.

2. For Wwindows, you'll need to download `make` for this part. Do your own research to find the best option for you, as I don't really use Windows so I can't really tell you which is the best alternative for it. Sorry!

### If you prepared everything you'll need to use RSGL3DS, then you're almost done! You now only need to download this repository with these steps in detail:
## **Step 1: Downloading the Repository**
Simple, just download and then unzip it!
## **Step 2: Configurating the Makefile**
In this makefile, you'll see 2 variables in the top, PATH and VERSION. You don't need to worry about VERSION, however you'll need to pay attention to PATH. In the PATH variable, you'll need to put the path of DevkitARM from your machine. These paths may or may not be accurate to your actual devkitPro path location, as you can customize it:


Windows - C:\devkitPro\devkitARM

Unix (Linux, macOS) - /opt/devkitpro/devkitARM
## **Step 3: Running make**
After you pasted the path in that variable, it's time to run Makefile! Open command prompt (or terminal if you're on a Unix OS) and then type `cd <the path to the folder, where you downloaded RSGL3DS>` (eg. if my download went to Downloads, I would need to do `cd /Users/eimamei/Downloads/RSGL-3DS-main` on Unix). Then run the command `make`. It'll output this:
```
2 Warnings:

1. You must have devkitPro 3DS-development installed into your machine.
!! 2. You need to edit this Makefile's PATH variable to include the path of devkitARM (for example, if the devkitARM's path is C:\devkitPro\devkitARM, you'll need to copy that path and paste it in the PATH variable's 'AddPathHere'). If ignored, it wont work !!


COMMANDS: make install, update, remove, credits
```
This is good, it means you're in the correct path. After that, run `sudo make install` (NOTE: If you're wondering why we're using `sudo` for this, it's because adding a file/folder to `/opt/` will require admin permissions).
## **Step 4: Almost done!**
If you didn't get any errors, it means you finished fully installing RSGL3DS, meaning you're almost done! Now in the next page, you'll be able to compile a script from the examples via RSGL3DS.