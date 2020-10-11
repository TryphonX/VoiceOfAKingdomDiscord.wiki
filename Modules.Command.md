The class all commands inherit for consistency.

#### Table of Contents
* [**Properties**](#properties)
  * [Name](#name)
  * [Abbreviations](#abbreviations)
  * [RequiredPermission](#requiredpermission)
  * [Description](#description)
  * [Parameters](#parameters)
* [**Methods**](#methods)
  * [Run(CommandHandler)](#runcommandhandler)

# Properties
## Name
The command's name. Usually, what follows the prefix.
```csharp
public string Name { get; protected set; }
```
Type: System.String
___

## Abbreviations
A list of abbreviations which will trigger the command.
```csharp
public List<string> Abbreviations { get; protected set; } = new List<string>();
```
Type: System.Collections.Generic.List\<T>
___

##  RequiredPermission
The permission needed to use this command.
```csharp
public Permission RequiredPermission { get; protected set; }
```
Type: [Modules.Permission](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.Permission)
___

## Description
The description of what the command does. Used for the help command.
```csharp
public string Description { get; protected set; }
```
Type: System.String
___

## Parameters
The parameters of the command. The key is the name of the parameter
and the value is its description. Used for the help command.
```csharp
public Dictionary<string, string> Parameters { get; protected set; }
```
Type: System.Collection.Generic.Dictionary<TKey, TValue>

<br><br><br>

# Methods
## Run([CommandHandler](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.CommandHandler))
Executes the command.
```csharp
public virtual void Run(CommandHandler cmdHandler)
```
Type: void
|  Parameter    |   Description     |
|:-------------:|:-----------------|
| cmdHandler    | The [CommandHandler](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.CommandHandler) calling this command. |