# Installation

* Add [Discord.Net](https://www.nuget.org/packages/Discord.Net/) from Nuget to `ACE.Server`.

  * Unfortunately adding this requires you to make some changes to ACE due to a [conflict between EF Core and async LINQ](https://entityframeworkcore.com/knowledge-base/60347952/ambiguous-call-when-using-linq-extension-method-on-dbset-t-).
  * To fix, do a Find-Replace with Regex in `ACE.Server` for these in:
    * `(= from.+$)`
      ...with:
      `$1.AsQueryable()`
    * `\.(Where|OrderBy|ContainsKey)`
      ...with:
      `.AsQueryable().$1`

* Add the file with the [DiscordRelay](https://github.com/aquafir/ACE/blob/server_duskfall/Source/ACE.Server/ACX/Discord/DiscordRelay.cs) to ACE

  * Set the RELAY_CHANNEL_ID to the channel ID used to mirror messages
  * Set other options if you'd like.

* Create a bot as described below.
  * Add it to your channel. 
  * Supply the credentials you get from it in `DiscordRelay`.

* Add this to the constructor of `GameMessageTurbineChat`:
  `ACE.Server.ACX.Discord.DiscordRelay.RelayIngameChat(message, senderName, chatType, channel, senderID, chatNetworkBlobType, chatNetworkBlobDispatchType);`

* Add this to `Program`:

  ```
  log.Info("Initializing Discord Relay...");
  ACX.Discord.DiscordRelay.Initialize();
  ```

  

# Your Bot

I was going to leave the credentials for the [bot I made](https://discord.com/api/oauth2/authorize?client_id=885963682411077663&permissions=8&scope=bot) in the repo but Discord scans and automatically invalidates them.  Better for you to make your own, anyways.



* Create (and customize if you want) an application at the [Developers Portal](https://discord.com/developers/applications/)
* Add a bot to the application under the `Bot` tab
  * Copy the `Token` to log in with the bot
* Go to the `OAuth2` tab.
  * Under `Scopes` check `bot` and copy the URL
  * Under `Permissions` add what's needed or go with `Administrator` for testing
* Go to the copied URL to add the bot to your Discord channel

