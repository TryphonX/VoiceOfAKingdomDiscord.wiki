#### Table of Contents
* [**Properties**](#properties)
	* [Name](#name)
	* [ImgUrl](#imgurl)
	* [Color](#color)
	* [Icon](#icon)
	* [General](#general)
	* [Folk](#folk)
	* [Noble](#noble)
* [**Methods**](#methods)
	* [Parse(string)](#parsestring)

# Properties
## Name
Returns the name of the person.
```csharp
public string Name { get; }
```
Type: System.String

___
## ImgUrl
Returns the person's thumbnail image url.
```csharp
public string ImgUrl { get; }
```
Type: System.String

___
## Color
Returns the embed color of the person.
```csharp
public Color Color { get; }
```
Type: Discord.Color

___
## Icon
Returns the unicode icon of the character.
```csharp
public string Icon { get; }
```
Type: System.String

___
## General
Returns the General (military requests person).
```csharp
public static Person General { get; }
```
Type: [Modules.Person](./Modules.Person)

___
## Folk
Returns a Folk (folk requests person).
```csharp
public static Person Folk { get; }
```
Type: [Modules.Person](./Modules.Person)

___
## Noble
Returns the Noble (noble requests person).
```csharp
public static Person Noble { get; }
```
Type: [Modules.Person](./Modules.Person)

<br><br><br>

# Methods
## Parse(string)
Parses a string to a person object.
```csharp
public static Person Parse(string type)
```
Type: [Modules.Person](./Modules.Person)
| Parameter	| Description												|
|:---------:|:--------------											|
| type		| The string to be parsed into a [Person](./Modules.Person).|