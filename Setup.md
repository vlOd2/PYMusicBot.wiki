# How to setup PYMusicBot V2
This guide will you show you how to setup PYMusicBot V2<br>
First install Python and the dependencies before proceeding with the rest of the guide

# 1. Dependencies
## Required packages
This bot needs the following packages: `discord.py (from Github), PyYAML, PyNaCl, yt-dlp`<br>
To install them, run the following commands:<br>
- **Windows**: `python -m pip install git+https://github.com/Rapptz/discord.py/ PyYAML PyNaCl yt-dlp`
- **Linux**: `python3 -m pip install git+https://github.com/Rapptz/discord.py/ PyYAML PyNaCl yt-dlp`

## Required in path
This bot needs FFmpeg and FFprobe to be in the path environment variable<br>
[Here](https://ffmpeg.org/download.html) you can find download instructions for FFmpeg and FFprobe<br>
- **Windows**: To add them to the path environment variable, you can move both of them in `C:\Windows`
- **Linux**: If you installed FFmpeg or FFprobe from a repository, you should already have them in `/usr/bin` (which is meant to be in `$PATH` already) otherwise you probably know what you are doing

# 2. Create a bot account
We need to create a bot account so PYMusicBot V2 can login<br>
Visit [the Discord developer portal](https://discord.com/developers/applications) and follow these steps:
1. Click on `New Application`
2. Click on `Bot` from the left sidebar
3. It will ask you to create a bot, so do that
4. Click on `Reset Token` and copy that token (we will need it shortly after)
5. Make sure to enable `Server Members Intent` as well (under `Privileged Gateway Intents`)

# 3. Download PYMusicBot
We need to now download the files of PYMusicBot<br>
Go to the [PYMusicBot](https://github.com/vlOd2/PYMusicBot) repository and then follow these steps:
1. Click on the `<> Code` button
2. Click on `Download ZIP`
3. Extract the folder `PYMusicBot-main` from the ZIP archive (you **must** extract it as PYMusicBot creates some files)
> [!WARNING]
> It is recommended to not edit any of the python files if you don't know what you are doing (especially ***config.py***!)

# 4. Getting the bot ready
1. Go in to the folder you just extracted and create a file called `token.txt`, in there, paste the token you have aquired from the Discord developer portal<br> 
> [!NOTE]
> Make sure there aren't spaces or anything as such other than the token in the file
2. Run "Main.py", it should be possible to double click it (Windows only)
3. It will instantly close, to fix that, you need to setup the config

# 5. Finishing up
You've have the bot ready to be used, but there is no server for it to be used in, follow these steps:<br>
1. Get the ID of server (guild) you want the bot to be used in
2. Open `config.json` and locate the field `OPERATING_GUILD`, replace the value `null` with the ID of the server (example: `"OPERATING_GUILD": 361634042317111296,`)
3. Keep `config.json` open and get the ID of the voice channel you want the bot to play music in
4. Run `Main.py` again, it will close after a few seconds. To fix that we need to add the bot to the target server, the bot should've provided a link in the logs, check the `logging` folder for the latest log, and then use that to add the bot into your server