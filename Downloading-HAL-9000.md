#Download through GIT
This miniguide is Windows oriented but you can do the same on Linux, through the console.

Assuming you have already installed the requirements, it's now time to install Red.

* Go to the folder you want to install HAL in. Right click. This is what you should see.

 ![Git Bash](https://camo.githubusercontent.com/ad9a5de873a1a70e7bdc000bed03529f25a159c2/687474703a2f2f692e696d6775722e636f6d2f33324d3456506f2e706e67)

* Open git bash and you should see a console similar to Windows' command prompt.

![Console](https://camo.githubusercontent.com/7a9b86732b2cd58c6cd182498ec200edb681a9f4/687474703a2f2f692e696d6775722e636f6d2f49557a313739502e706e67)

* Type (well, copy/paste):

         git clone -b master --single-branch https://github.com/AnsonRS/HAL-9000.git HAL-9000

Git should now start downloading the files and put everything into a folder called "HAL-9000".

This is pretty much it. If you haven't already, [https://discordapp.com/](make an account for your bot) and join your own server with it.

Enter the folder, run startHAL.bat (or startHALLoop.bat for auto restart in case of error) and follow the instructions.

And we're done.

##Updates:

Now, every time you want to update Red and there's a new version available, all you have to do is go into the folder "HAL-DiscordBot", open git bash and type

          git pull

This will then begin to pull updates into the folder you installed it in. 