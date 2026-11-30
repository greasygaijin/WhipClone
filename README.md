Clone of Community Translation Tool from the Whiplash Team.

Check Branches for individual Repos (Inside the ZIPs), 
Clone this one for the whole package raw.

Windows only for now: Linux support isn't in this release. Tomorrow we'll release a document to help you patch in Linux support with Claude, if you can't manage it on your own.


BEFORE YOU START: WHAT YOU NEED
```
- A Windows 10 or Windows 11 PC with an AMD or NVIDIA graphics card.
- Windows Firewall turned on. The launcher will not start a game without it.
- Your own copy of the game: the folder that has game_scarlett_master.exe in it.
- The Whiplash zip, from the official Whiplash post only. It holds three folders: Whiplash-Launcher, Whiplash-AMD and Whiplash-NVIDIA.
- An internet connection for Part 1 and the first compile in Part 5.
Stay safe: Whiplash never comes as a ready-made .exe download. If someone sends you a "Whiplash.exe" or a "pre-built" game, do not run it.
```

PART 1: INSTALL THE TWO BUILD TOOLS
```
You build the game program yourself, on your own PC. These two free tools do that.
1. Go to rustup.rs and download rustup-init.exe. Run it. When it asks, press 1 and then Enter.
2. Go to visualstudio.microsoft.com/downloads. Scroll to Tools for Visual Studio and download Build Tools for Visual Studio. Run it.
3. In the installer, tick Desktop development with C++. Click Install and wait for it to finish.
4. Restart your PC.
```

PART 2: UNZIP WHIPLASH
```
1. Make a folder called C:\Whiplash.
2. Unzip the Whiplash zip into it. You should now have C:\Whiplash\Whiplash-Launcher, C:\Whiplash\Whiplash-AMD and C:\Whiplash\Whiplash-NVIDIA.
3. Remember which one matches your card: AMD card = Whiplash-AMD, NVIDIA card = Whiplash-NVIDIA.
Tip: keep the folder names short and simple. Do not use a folder with a % sign in its name.
```

PART 3: INSTALL THE LAUNCHER
```
1. Open the folder C:\Whiplash\Whiplash-Launcher.
2. Click the address bar at the top of the folder window, type powershell and press Enter. A blue window opens.
3. Copy this line, paste it into the blue window with a right-click, and press Enter: powershell -NoProfile -ExecutionPolicy Bypass -File .\Install-Whiplash.ps1
4. A Whiplash Launcher shortcut appears on your desktop. Close the blue window.
5. Double-click Whiplash Launcher on your desktop.
6. Read the notice and click I understand. When it asks about logs, click Keep off.
```

PART 4: CONNECT YOUR GAME AND YOUR WHIPLASH FOLDER
```
1. Click Settings on the left.
2. Next to Game folder, pick the folder that has game_scarlett_master.exe in it.
3. Next to Branch / Build folder, pick C:\Whiplash\Whiplash-AMD (AMD card) or C:\Whiplash\Whiplash-NVIDIA (NVIDIA card).
4. Click Save folders. The button turns green.
5. Optional but good: click Hash Check, then Check game files. When it is done, Game files at the bottom left turns green.
```

PART 5: BUILD THE GAME PROGRAM
This uses the launcher's own compiler tool. You only do it once, and again when you get a new Whiplash zip.
```
1. Click Build & tools on the left. Find the Compile box.
2. Check SOURCE FOLDER. It should show your Whiplash-AMD or Whiplash-NVIDIA folder. If it does not, click Change and pick it.
3. Look at PREREQUISITES. Every line should have a tick. If a line says something is missing, it names it: install that tool (see Part 1), then close and reopen the launcher.
4. Under PROFILE, leave diag selected.
5. Click Start compile. A black window opens and fills with text. The first time can take a while, often 10 minutes or more. Leave it alone.
6. When the black window says Finished, go back to the launcher and click Use this build. Then close the black window.
If the black window shows red "error" lines instead of Finished, check that Part 1 is done and that your PC was restarted, then click Start compile again.
```

PART 6: BLOCK THE BUILD FROM THE INTERNET
Required once for each new build. The game runs fully offline.
```
1. Click Play on the left. Under Build, pick the build you just made.
2. Click Block (admin). Windows asks for permission: click Yes.
3. A second window opens and finishes in a few seconds. Close it.
4. The badge next to the build turns green and says Contained. If it does not, click Check.
```

PART 7: PLAY
This is all you do from now on.
```
1. Open Whiplash Launcher from your desktop and click Play.
2. Leave the settings as they are: Ray tracing on, resolution 1440p → 4K, Series X.
3. Click LAUNCH.
4. The first time, it says Shaders are cold. Click Warm up & Launch and wait for the bar to finish. The game then starts by itself. Next time it starts much faster.
5. To quit, close the game window or click STOP in the launcher.
Your saves: the launcher copies your saves to a backup folder before every launch. You can open it from Logs → Backups folder.
```
IF SOMETHING IS WRONG: QUICK FIXES
```
- LAUNCH is grey and says "Not ready": Read the line under it. It says what is missing, usually Part 4 or Part 6.
- "Direct3D 12" at the bottom is orange: Click it and follow the steps. That usually means updating your graphics driver and running Windows Update. Then click Check again.
- "Build not contained": Do Part 6 again. Make sure Windows Firewall is turned on.
- The game closes by itself after a while: Close other programs and restart your PC before playing. The launcher's Memory guard in Settings stops the game before Windows runs out of memory.
- You got a new Whiplash zip: Unzip it over the old folders, then do Part 5, Part 6 and Part 7 again.
```
