The class used to handle the commands of the bot.

#### Table of Contents
* [**Properties**](#properties)
  * [Args](#args)
  * [Msg](#msg)
  * [Commands](#commands)
* [**Methods**](#methods)
  * [Run()](#runcommandhandler)

# Properties
## Args
A list of all the words of the message the command was triggered by, excluding the prefix and the command.
```csharp
public List<string> Args { get; private set; }
```

Type: List\<string>
___

## Msg
The message that triggered the command.
```csharp
public SocketMessage Msg { get; private set; }
```

Type: [Discord.WebSocket.SocketMessage](https://discord.foxbot.me/docs/api/Discord.WebSocket.SocketMessage.html)
___

## Commands
A list of all the commands of the bot.
```csharp
public static List<Command> Commands { get; }
```

Type: List<[Command](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.Command)>

<br><br><br>

# Methods
## Run([Discord.WebSocket.SocketMessage](https://discord.foxbot.me/docs/api/Discord.WebSocket.SocketMessage.html))
Executes the command.
```csharp
public void Run(SocketMessage msg)
```
Type: void
|  Parameter    |   Description     |
|:-------------:|:-----------------|
| msg    | The [SocketMessage](https://discord.foxbot.me/docs/api/Discord.WebSocket.SocketMessage.html) that triggered the execution of the command. |