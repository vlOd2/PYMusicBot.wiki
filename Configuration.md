# Configuration
This page contains information about everything to know about `config.yml` (the configuration file)

# Introduction
Unlike previous revisions of PYMusicBot, V2 doesn't need any configuration to properly work!<br>
However, it's very likely that you will need to configure PYMusicBot, as the initial configuration is pretty bare bones

# Syntax
PYMusicBot V2 (unlike V1) uses [YAML](https://yaml.org/)<br>
The syntax is very human friendly and designed to be easy to use<br>
You can reference [this](https://en.wikipedia.org/wiki/YAML) for more details

# Entry explanations
### AdminRoles
The roles which are classified as administrators (PYMusicBot ones)<br>
By default, this entry is empty

### AdminUsers
The user IDs which are classified as administrators (PYMusicBot ones)<br>
By default, this entry is empty

### BannedChannels
The channel IDs which are disallowed from starting player instances in<br>
By default, this entry is empty

### BannedUsers
The user IDs which are prohibited from using any commands (the commands will time out)<br>
By default, this entry is empty

### FlipURLHostWhitelist
Value that indicates if `URLHostWhitelist` acts as a blacklist instead of a whitelist<br>
By default, this entry is set to `false`

### PresenceText
Value that is used for the bot's presence (playing status)<br>
By default, this entry is set to `music to you!`

### URLHostWhitelist
A list containing regex paterns of the allowed hostnames to play from<br>
By default, this entry is set to
```
- youtube.com
- '*.youtube.com'
- youtu.be
- cdn.discordapp.com
```

### YTDLPExtractors
A list containing all the extractors to use from `yt-dlp`<br>
You can find a full list of all extractors [here](https://github.com/yt-dlp/yt-dlp/blob/master/yt_dlp/extractor/_extractors.py)<br>
> [!WARNING]
> Make sure to not include the `IE` part at the end

> [!CAUTION]
> It is not recommended to include a lot of extractors, as it will dramatically increase play times, sometimes causing time outs

> [!IMPORTANT]
> Playlists are currently not supported, so **DO NOT INCLUDE `YoutubePlaylistIE` NOR `YoutubeTabIE`**

By default, this entry is set to
```
- Youtube
- YoutubeYtBe
- YoutubeTruncatedID
- YoutubeTruncatedURL
- YoutubeConsentRedirect
- YoutubeSearch
- Generic
```

