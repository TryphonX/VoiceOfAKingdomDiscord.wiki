The main class of the application. Contains properties used
throughout the application.

#### Table of Contents
* [**Properties**](#properties)
  * [Client](#client)
  * [GameMgr](#gamemgr)

# Properties
## Client
```csharp
public static DiscordSocketClient Client { get; private set; }
```
Type: [Discord.WebSocket.WebSocketClient](https://discord.foxbot.me/docs/api/Discord.WebSocket.DiscordSocketClient.html)
___
## GameMgr
```csharp
public static GameManager GameMgr { get; private set; }
```
Type: [Modules.GameManager](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.GameManager)