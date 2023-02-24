
## RPI / Arm setup:
1. Git clone or download this repository and extract it
2. Install requirements using either ```pip install -r requirements.txt``` or ```pip3 install -r requirements.txt``` inside the extracted folder.
3. [Setup a Discord Bot Account](https://discordpy.readthedocs.io/en/latest/discord.html)
4. Copy .env_example to .env
5. Open .env in a text editor or ide:
- Set MYFANCYTOKEN to your bot token
- Set USERNAME to your aternos username
- Set PASSWORD to your aternos password
- Set GUILDID to the id of the discord server you're going to run the bot in
6. Setup Chromium 
   1. `sudo apt-get install chromium-browser`
   2. `sudo apt-get install chromium-chromedriver`
7. To start the bot run this command: ```python3 Bot.py```

## Troubleshooting:
Visit the [troubleshooting wiki](https://github.com/kozabrada123/Aternos-On-Discord-Update/wiki/Troubleshooting) page for common issues and fixes