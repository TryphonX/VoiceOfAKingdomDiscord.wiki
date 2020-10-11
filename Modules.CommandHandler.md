The class used to handle the commands of the bot.

#### Table of Contents
* [Properties](#properties)
  * [Args](#args)
  * [Msg](#msg)
  * [Commands](#commands)
* [Methods](#methods)
  * [Run()](#runcommandhandler)

# Properties
## Args
```csharp
public List<string> Args { get; private set; }
```
A list of all the words of the message the command was triggered by, excluding the prefix and the command.

Type: List\<string>
___

## Msg
```csharp
public SocketMessage Msg { get; private set; }
```
The message that triggered the command.

Type: [Discord.WebSocket.SocketMessage](https://discord.foxbot.me/docs/api/Discord.WebSocket.SocketMessage.html)
___

## Commands
A list of all commands.
```csharp
public static List<Command> Commands { get; }
```

Type: List<[Command](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.Command)>
<br><br><br>

# Methods
## Run([CommandHandler](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.CommandHandler))
Executes the command.
```csharp
public void Run(CommandHandler cmdHandler)
```