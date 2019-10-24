# Hosted
If you would like to add Kyogre to your server but do not want to self-host, please contact @tehstone#8448 on discord to get started.

# Self Hosting
If you would like to self host, you should follow these steps before running Kyogre for the first time.

## Regions
Kyogre was designed around the concept of splitting reports by sub-areas within a larger Discord server.
For example, a server covering an entire city might have regions for each neighborhood.
Or several smaller, adjacent cities might have regions all on one server.

You should first determine the regions you wish to use on your server, even if it will just be one for the entire server.
Edit the `region_data.json` file, replacing the guild id with the id of your server and setting a region name. You can include as many regions as you would like.

## Gyms and Pokestops
Once you have started running Kyogre there is not currently a method to add Gyms and Pokestops in bulk, but there are commands to add these one at a time.

For this reason, it is recommended that you populate the `gym_data.json` and `pokestop_table.json` files prior to first running Kyogre. Use the provided `gym_data_example.json` file as a template to create your data file, use regions defined in the `region_data.json` file created previously.

# **`Starting Kyogre`**

1. Create a Bot user in the [Discord Developers panel](https://discordapp.com/developers/applications/me):
   - Click `New App`
   - Add an App Name, Description and App Icon (which will be initial bot avatar image)
   - Click `Create App`
   - Click `Create a Bot User`
   - Copy down your Client ID in the App Details box at the very top
   - In the App Bot User box, click to reveal Token and copy it down
   - *Optional:* Tick the Public Bot tickbox if you want to allow others to invite your bot to their own server.

1. Download the files in this repository, or your own fork if you intend to modify source

1. Copy the bot config template `config_blank.json`, rename to `config.json` and edit it:
   - `bot_token` is the Token you copied down earlier from the Discord Developers page and requires quotes as it's a string.
   - `default_prefix` is the prefix the bot will use by default until a guild specifies otherwise with the `set prefix` command
   - `master` is your personal discord account ID. This should be a long set of numbers like `174764205927432192` and should not have quotes around it, as it's an `int` not a string.
     * You can get your ID by enabling Developer Mode on the Discord Client, in `User Settings` > `Appearance` > `Advanced`, which then enables you to right-click your username in chat and select the option `Copy ID`
     * Another method is to mention yourself in chat and add `\` directly behind the mention for it to escape the mention string that's created, revealing your ID.
   - `type_id_dict` specifies what Pokemon Type emojis to use for your bot.  
      - By default, it assumes you have the emojis in your own discord guild, and doesn't use the specific external emoji format.  If you intend to allow the bot on multiple guilds, you will want to setup the external emoji strings.

1. Invite your Bot's User to your guild:
   - Get the Client ID you copied earlier from the Discord Developers page and replace the text `<CLIENT_ID>` with it in the following URL:  
   `https://discordapp.com/oauth2/authorize?client_id=<CLIENT_ID>&scope=bot&permissions=268822608`
   - Go to the URL, select your server and click `Authorize`
   - Verify you aren't a robot (if the captcha doesn't appear, disable your adblocker)
  


1. Run the launcher from the command prompt or terminal window:  
   `python3 launcher.py`

   If successful, it should send "Starting up..." as well as basic info on startup.

1. Now type `!configure` in your server to start the configuration process.

Not all settings or features are included in the configuration, you will want to refer to the other help pages in this wiki for additional admin and setup commands.
