******Working Step by Step Stay In Tarkov Installation Guide******
****Preparations****
Before we begin, please make sure the latest version of Escape From Tarkov has been downloaded and installed using the Battlestate Games Launcher. Stay In Tarkov will not work with an outdated or illegitimate copy of the game.

Throughout the guide, we will refer to **COOP TARKOV as the root directory** for installing Stay In Tarkov. In this directory, **we’ll create three separate folders** to keep things organized:

A server folder for the SPT-AKI **server**.
A launcher folder for the SIT **Launcher**.
A **game** folder for the Escape From Tarkov game files.
Consider using a tool like [7zip](https://7-zip.org/) or [WinRAR](https://www.win-rar.com/start.html?&L=0) to unzip compressed files.
![Képkivágás](https://github.com/KoviUbi62/SIT.Core/assets/137239366/7266b9ff-8dd4-480b-a8a9-524151c1fe92)

****Installation****
1. **[SIT Launcher]**([https://github.com/paulov-t/SIT.Launcher/releases](https://github.com/paulov-t/SIT.Launcher/releases)) (using auto install)
Download the latest release of the SIT Launcher from the [Releases](https://github.com/paulov-t/SIT.Launcher/releases) page.

Unzip file and **extract contents to COOP TARKOV/launcher**.
![Képkivágás2](https://github.com/KoviUbi62/SIT.Core/assets/137239366/b5d2655b-7652-42c4-bf5a-57e970fd83cb)

**Run SIT.Launcher.exe**.

The first time you run the launcher, **it will prompt you for an installation**:

“**No OFFLINE install found. Would you like to install now?**”

Click “**Yes**”.

**Select COOP TARKOV/game as the installation directory**.

**Let the launcher copy your game files**, this can take a few minutes. **DO NOT TAB OUT**.
![Képkivágás1](https://github.com/KoviUbi62/SIT.Core/assets/137239366/fff510cd-fc52-46b0-8b2f-7f26f7eec4c9)

2. **[SPT-AKI Server]**([https://dev.sp-tarkov.com/SPT-AKI/Stable-releases/releases](https://dev.sp-tarkov.com/SPT-AKI/Stable-releases/releases))
**Download the latest release of the SPT-AKI Server** from the [Releases](https://dev.sp-tarkov.com/SPT-AKI/Stable-releases/releases) page.
Unzip file and **extract contents to COOP TARKOV/server**.
![Képkivágás3](https://github.com/KoviUbi62/SIT.Core/assets/137239366/d780c5a2-7289-4136-85b1-78c222ea81af)

3. **[SIT Server Mod]**([https://github.com/paulov-t/SIT.Aki-Server-Mod](https://github.com/paulov-t/SIT.Aki-Server-Mod))
**Download the server mod’s zip file** from [GitHub](https://github.com/paulov-t/SIT.Aki-Server-Mod) (look for it under the big green button: Code > Download Zip).
Unzip file and **extract contents to COOP TARKOV/server/user/mods**.
![rfg](https://github.com/KoviUbi62/SIT.Core/assets/137239366/10132917-e279-4f88-9856-094ea596d8c7)

**The user/mods directory is automatically created when the server is run the first time. Run Aki.Server.exe to create the folder. Stop and close the server once the directory has been created** so we can continue the installation process.

****Hamachi server guide(the one I use)****
**Skip if your friend is hosting server.**
**Download [SIT.Aki server mod]**(**[https://github.com/paulov-t/SIT.Aki-Server-Mod](https://github.com/paulov-t/SIT.Aki-Server-Mod)**) and install that as you would install any other mod to AKI Server.**(server/user/mods/)**
**The folder path to the mod should look like this:**
**C:\COOP TARKOV\Server\user\mods\SIT.Aki-Server-Mod-master**
**To make sure you dont have extra folders the SIT.Aki-Server-Mod-master should have package.json inside it.**
**Configure http.json** and **coopconfig.json** to **use Hamachi Ipv4 for both http.json and coopconfig.json ip adresses**.
**And still dont use 127.0.0.1 or Localhost!**
**Start the Aki.server as administrator then open SIT.Launcher and after typing in the login info press LAUNCH.**
****Installing SIT.Launcher and SIT.Core as a client.****
**Create folder** called "**AkiSupport**" **inside** "**Launcher**" folder.
**Create folders inside "AkiSupport" so that paths look like this:**
**C:\SPCOOP\Launcher\AkiSupport\Bepinex\Patchers**
**C:\SPCOOP\Launcher\AkiSupport\Bepinex\Plugins**
**C:\SPCOOP\Launcher\AkiSupport\Managed\**
****The game launching order is:****
**Start the Aki.server inside the server folder.**
**Start SIT.Launcher inside the launcher folder and change the server field to have your friends Ip in it.**
**If your friend is hosting the server copy their Hamachi Ipv4 in the SIT.Launcher from the Hamachi client, if you are the host copy your own Hamachi Ipv4, 127.0.0.1 wont work!******Only change the IP, not the http/ and port number.****
Example: http://100.100.100.100:6969/
**Input desired username and password, you'll use this every time to log in.**
The username and password is **stored** as a plain text **on the host's computer**, ****do not use any username / password you use somewhere else**** or do not wish for the host to see!
**After logging in press LAUNCH, it should start the game.**

****Go to launchers settings and make sure you have "Automatically Install SIT", "Force Install Latest SIT..." and "Automatically Install AKi Support" enabled.****

****After loading up the game the host has to start playing on a map, after loading in completely the client can join the match after ensuring their items!****
****The items spawn different for both the host and client!****
****Only 1 coop match can be played at once, because it runs on 1 server. If the client dies, he has to wait for the host to create another match!****
****If the host dies it kicks out the client as well!****
This mod isn't perfect so expect some bugs. For help visit the [discussions](https://github.com/paulov-t/SIT.Core/discussions) at the original post.

**Enjoy!**

******Working mods for the best experience:******

[BETTERSPAWNSPLUS](https://hub.sp-tarkov.com/files/file/1002-betterspawnsplus/?highlight=betterspaw)-makes the AI spawn where normal players hang around and randomizes it

[SAIN 2.0](https://hub.sp-tarkov.com/files/file/1062-sain-2-0-solarint-s-ai-modifications-full-ai-combat-system-replacement/)-introduces different player types into the game with AI being able to react to virtually every situation like a real one **(requires a mod called [BigBrain](https://hub.sp-tarkov.com/files/file/1219-bigbrain/#overview))**

[NO BUSH ESP](https://hub.sp-tarkov.com/files/file/903-no-bush-esp/)-makes AI not see trough bushes

[LUA'S FLEA MARKET PRICE UPDATER](https://hub.sp-tarkov.com/files/file/353-lua-s-flea-market-price-updater/)-updates fleemarket prices to the live one in intervals

******IMPORTANT******

Always read after where you're supposed to put the mod file. There're **two types**: the one that goes in **server/user/mods** and the other one is **server/BepInEx/plugins**(usually comes with a single .dll file).