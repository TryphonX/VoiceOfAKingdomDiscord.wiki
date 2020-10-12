#### Table of Contents
* [**Constructors**](#constructors)
	* [KingdomStatsClass()](#kingdomstatsclass)
	* [KingdomStatsClass(short, short, short, short)](#kingdomstatsclassshort-short-short-short)
* [**Properties**](#properties)
	* [Folks](#folks)
	* [Military](#military)
	* [Nobles](#nobles)
	* [Wealth](#wealth)
* [**Methods**](#methods)
	* [InvertReputations()](#invertreputations)
	* [IncValues(short, short, short, short)](#incvaluesshort-short-short-short)
* [**Overloads**](#overloads)
	* [Operator +](#operator+)

# Constructors
## KingdomStatsClass()
Creates a KingdomStatsClass instance with random property values.
```csharp
public KingdomStatsClass()
```

___
## KingdomStatsClass(short, short, short, short)
Creates a KingdomStatsClass instance with specific values.
```csharp
public KingdomStatsClass(short folks = 0, short nobles = 0, short military = 0, short wealth = 0)
```

<br><br><br>

# Properties
## Folks
The player's reputations with the folks.
```csharp
[Range(0, 100)]
public short Folks { get; set; }
```
Type: System.short

___
## Nobles
The player's reputations with the nobles.
```csharp
[Range(0, 100)]
public short Nobles { get; set; }
```
Type: System.short

___
## Military
The player's reputations with the military.
```csharp
[Range(0, 100)]
public short Military { get; set; }
```
Type: System.short

___
## Wealth
The kingdom's wealth.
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
## IncValues(short, short, short, short)
Increments the values of its instance accordingly.
```csharp
public void IncValues(short incFolks = 0, short incNobles = 0, short incMilitary = 0, short incWealth = 0)
```
Type: void

<br><br><br>

# Overloads
## Operator +
Adds up two KingdomStatsClass instances' stats. 
```csharp
public static KingdomStatsClass operator +(KingdomStatsClass kingdomStats, KingdomStatsClass incKingdomStats)
```
Type: [Game.KingdomStatsClass](./Modules.Game.KingdomStatsClass)