#### Table of Contents
* [**Constructors**](#constructors)
	* [KingdomStats()](#kingdomstats)
	* [KingdomStats(short, short, short, short)](#kingdomstatsshort-short-short-short)
* [**Properties**](#properties)
	* [Folks](#folks)
	* [Military](#military)
	* [Nobles](#nobles)
	* [Wealth](#wealth)
* [**Methods**](#methods)
	* [InvertReputations()](#invertreputations)
	* [Inc(short, short, short, short)](#incshort-short-short-short)
	* [ToString()](#tostring)
	* [Parse(string)](#parsestring)
* [**Overloads**](#overloads)
	* [operator +](#operator+)

# Constructors
## KingdomStats()
Creates a KingdomStats instance with random property values.
```csharp
public KingdomStats()
```

___
## KingdomStats(short, short, short, short)
Creates a KingdomStats instance with specific values.
```csharp
public KingdomStats(short folks = 0, short nobles = 0, short military = 0, short wealth = 0)
```
| Parameter	| Description									|
|:---------:|:--------------								|
| folks		| The player's reputation with the folks.		|
| nobles	| The player's reputation with the military.	|
| military	| The player's reputation with the nobles.		|
| wealth	| The Kingdom's wealth.							|

<br><br><br>

# Properties
## Folks
The player's reputation with the folks.
> Note: This property has a range from 0 to 100.
```csharp
[Range(0, 100)]
public short Folks { get; set; }
```
Type: System.short

___
## Nobles
The player's reputation with the nobles.
> Note: This property has a range from 0 to 100.
```csharp
[Range(0, 100)]
public short Nobles { get; set; }
```
Type: System.short

___
## Military
The kingdom's reputation with the military.
> Note: This property has a range from 0 to 100.
```csharp
[Range(0, 100)]
public short Military { get; set; }
```
Type: System.short

___
## Wealth
The kingdom's wealth.
> Note: This property has a range from 0 to 100.
```csharp
[Range(0, 100)]
public short Wealth { get; set; }
```
Type: System.short

<br><br><br>

# Methods
## InvertReputations()
_Almost_ fully inverts the reputations (wealth not affected).
```csharp
public void InvertReputations()
```
Type: void

___
## Inc(short, short, short, short)
Increments the values of its instance accordingly.
```csharp
public void Inc(short folks = 0, short nobles = 0, short military = 0, short wealth = 0)
```
Type: void
| Parameter		| Description									|
|:---------:	|:--------------								|
| folks			| The reputation to be added to the folks.		|
| nobles		| The reputation to be added to the military.	|
| military		| The reputation to be added to the nobles.		|
| wealth		| The wealth to be added.						|

___
## ToString()
Returns a string of the object's values.
```csharp
public override string ToString()
```
Type: System.String

___
## Parse(string)
Parses a string into a KingdomStats object.
```csharp
public static KingdomStats Parse(string s)
```
Type: [Modules.KingdomStats](./Modules.KingdomStats)
| Parameter		| Description				|
|:---------:	|:--------------			|
| s				| The string to parse.		|

<br><br><br>

# Overloads
## operator +
Adds up two KingdomStats instances' stats. 
```csharp
public static KingdomStats operator +(KingdomStats kingdomStats, KingdomStats incKingdomStats)
```
Type: [Modules.KingdomStats](./Modules.KingdomStats)