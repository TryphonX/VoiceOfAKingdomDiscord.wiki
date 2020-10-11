The class used to handle the commands of the bot.

#### Table of Contents
* [**Properties**](#properties)
	* [Token](#token)
	* [OwnerID](#ownerid)
	* [IsDebug](#isdebug)
	* [Prefix](#prefix)
* [**Methods**](#methods)
	* [Reload()](#reload)

# Properties
## Token
Returns the bot's token.
```csharp
public static string Token { get; }
```
Type: System.String

___
## OwnerID
Returns the owner's discord user ID.
```csharp
public static string OwnerID { get; }
```
Type: System.String

___
## IsDebug
Returns true if the app is in DebugMode.
```csharp
public static bool IsDebug { get; }
```
Type: System.Boolean

## Prefix
Returns the prefix used for the commands.
```csharp
public static string Prefix { get; }
```
Type: System.String

<br><br><br>

# Methods
## Reload()
Updates all properties with the new values from the config file.
```csharp
public static void Reload()
```
Type: void