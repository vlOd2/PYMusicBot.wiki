# How to setup PYMusicBot
This guide will you show you how to setup PYMusicBot<br>
First install Python and the dependencies before proceeding with the rest of the guide

# 1. Dependencies
## Required packages
This bot needs the following packages: `PyNaCl, discord.py, yt-dlp`<br>
To install them, run the following commands:<br>
- Windows: `python -m pip install PyNaCl discord.py yt-dlp`
- Linux: `python3 -m pip install PyNaCl discord.py yt-dlp`

## Required in path
This bot needs FFmpeg and FFprobe to be in the path environment variable<br>
[Here](https://ffmpeg.org/download.html) you can find download instructions for FFmpeg and FFprobe<br>
To add them to the path environment variable (Windows only), you can move both of them in `C:\Windows`

# 2. Create a bot account
We need to create a bot account that the bot will use<br>
Visit [the Discord developer portal](https://discord.com/developers/applications) and follow these steps:
1. Click on "New Application"
2. Click on "Bot" from the left sidebar
3. It might ask you to create a bot, if it does, do that
4. Click on "Reset Token" and copy that token (we will need it shortly after)
5. Make sure to enable "Message Content Intent" as well

# 3. Download PYMusicBot
We need to now download the files of PYMusicBot<br>
Go to the [PYMusicBot](https://github.com/vlOd2/PYMusicBot) repository and then follow these steps:
1. Click on the "<> Code" button
2. Click on "Download ZIP"
3. Extract the folder "PYMusicBot-main" from the ZIP archive (you **must** extract it as PYMusicBot creates some files)

# 4. Getting the bot ready
1. Go in to the folder you just extracted and create a file called token.txt, in there, paste the token you have aquired from the Discord developer portal<br> 
**_MAKE SURE THERE ARE NO SPACES OR ANYTHING ELSE OTHER THAN THE TOKEN IN THE FILE_**
2. Run "Main.py", it should be possible to double click it (Windows only)
3. It will instantly close, to fix that, you need to setup the config

# 5. Finishing up
You've have the bot ready to be used, but there is no server for it to be used in, follow these steps:<br>
1. Get the ID of server (guild) you want the bot to be used in
2. Open `config.json` and locate the field `OPERATING_GUILD`, replace the value `null` with the ID of the server (example: `"OPERATING_GUILD": 361634042317111296,`)
3. Keep `config.json` open and get the ID of the voice channel you want the bot to play music in
4. Locate the field `VOICE_CHANNEL` in `config.json`, replace the value `null` with the ID of the voice channel (example: `"VOICE_CHANNEL": 361634042317111301,`)
5. Run `Main.py` again, it will close after a few seconds. To fix that we need to add the bot to the target server, the bot should've provided a link in the logs, check the `logging` folder for the latest log, and then use that to add the bot into your server