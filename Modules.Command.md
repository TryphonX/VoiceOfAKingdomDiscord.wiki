The class all commands inherit for consistency.

#### Table of Contents
* [Properties](#properties)
  * Name
  * Abbreviations
  * RequiredPermission
  * Description
  * Description
  * Parameters
* [Methods](#methods)
  * Run()

## Properties
#### `string` Name
___
The command's name. Usually, what follows the prefix.
<br><br><br>

#### `List<string>` Abbreviations
___
A list of abbreviations which will trigger the command.
<br><br><br>

#### [Permission](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.Permission) RequiredPermission
___
The permission needed to use this command.
<br><br><br>

#### `string` Description
___
The description of what the command does. Used for the help command.
<br><br><br>

#### `Dictionary<string, string>` Parameters
___
The parameters of the command. The key is the name of the parameter
and the value is its description. Used for the help command.

## Methods
#### `void` Run([CommandHandler](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.CommandHandler) cmdHandler)
Executes the command.