#### Table of Contents
* [**Properties**](#properties)
	* [UnicodeAccept](#unicodeaccept)
	* [UnicodeReject](#unicodereject)
	* [Version](#version)
	* [Msg](#msg)
	* [Collaborators](#collaborators)
	* [MonthsWith31Days](#monthsWith31Days)
	* [EmptyEmbedField](#emptyembedfield)
* [**Methods**](#methods)
	* [Log(string)](#logstring)
	* [LogWarn(string)](#logwarnstring)
	* [LogError(string)](#logerrorstring)
	* [DebugLog(object, bool)](#debuglogobject-bool)
	* [GetRandomDate()](#getrandomdate)
	* [RoundToX(int, int)](#roundtoxint-int)
	* [Check0To100Range(short)](#check0to100rangeshort)

# Properties
## UnicodeAccept
Returns ✅.
```csharp
public static string UnicodeAccept { get; }
```
Type: System.String

___
## UnicodeReject
Returns ⛔.
```csharp
public static string UnicodeReject { get; }
```
Type: System.String

<br><br><br>

# Methods
## Log(string)
Prints a message on the console.
```csharp
public static void Log(string msg)
```
Type: void
|  Parameter    |   Description     						|
|:-------------:|:-----------------							|
| msg    		| The message to be printed on the console. |

___
## LogWarn(string)
Prints a warning message on the console.
```csharp
public static void LogWarn(string msg)
```
Type: void
|  Parameter    |   Description     						|
|:-------------:|:-----------------							|
| msg    		| The message to be printed on the console. |

___
## LogError(string)
Prints an error message on the console.
```csharp
public static void LogError(string msg)
```
Type: void
|  Parameter    |   Description     						|
|:-------------:|:-----------------							|
| msg    		| The message to be printed on the console. |

___
## DebugLog(object, bool)
Prints a Debug message on the console, if the app is in DebugMode.
```csharp
public static void DebugLog(object msg, bool skipOneFrame = false)
```
Type: void
|  Parameter    |   Description     						|
|:-------------:|:-----------------							|
| msg    		| The object to be printed on the console. 	|
| skipOneFrame  | The bool that determines whether to skip one extra stack frame for the message or not. |

___
## GetRandomDate()
Returns a random Date from 1600AC to today.
```csharp
public static DateTime GetRandomDate()
```
Type: System.DateTime

___
## RoundToX(int, int)
Returns the closest multiple of a specific number.
```csharp
public static int RoundToX(int num, int roundTo = 10)
```
Type: System.Int32
|  Parameter    |   Description     |
|:-------------:|:-----------------|
| num    | The int the method looks around for multiples. |
| roundTo    | The number which multiples the method is looking for. |

___
## Check0To100Range(short)
Returns the short if it's in the 0-100 range. If it is greater than 100, it returns 100. If it is less than 0, it returns 0. 
```csharp
public static int Check0To100Range(short stat)
```
Type: System.Int16
|  Parameter    |   Description     |
|:-------------:|:-----------------|
| stat    | The number to check for its range |