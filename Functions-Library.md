# Functions Library

A library for all *public* Chat Wheel Redux functions. Whether a function is public or not is denoted in the function header. Private functions can still be used, but could have their behavior changed or removed without warning.

## Main
Non Chat Wheel specific functions that are used as utility functions.
### fnc_bearingToDirection
Converts a bearing, a number from 0 to 360 inclusive, to a localized direction name.

**Parameters**
| Name     | Description | Type   | Default Value |
|:---------|-------------|--------|---------------|
| _bearing | Bearing     | NUMBER | Required      |

**Returns**

Localized direction name \<STRING\>

**Example**
```sqf
90 call CWR_main_fnc_getDirFromBearing; // Returns "East"
```

### fnc_getNearbyPlayers
Returns an array of players near a given position.

**Parameters**
| Name         | Description                     | Type   | Default Value |
|:-------------|---------------------------------|--------|---------------|
| _positionAGL | Position in format PositionAGL. | ARRAY  | Required      |
| _radius      | Radius in meters.               | NUMBER | Required      |

**Returns**

Array of player units \<ARRAY\>

**Example**
```sqf
[getPosAGL player, 30] call CWR_main_fnc_getNearbyPlayers;
```

### fnc_isPlayer
Checks if a given unit is a player, includes remote controlled units by default.

**Parameters**
| Name                     | Description                      | Type   | Default Value |
|:-------------------------|----------------------------------|--------|---------------|
| _unit                    | Unit                             | OBJECT | Required      |
| _includeRemoteControlled | Include remote controlled units. | BOOL   | Required      |

**Returns**

Array of player units \<ARRAY\>

**Example**
```sqf
[getPosAGL player, 30] call CWR_main_fnc_getNearbyPlayers;
```

### fnc_sortByDistance
Sorts an array of objects based on distance from a given position.

**Parameters**
| Name         | Description                                              | Type  | Default Value |
|:-------------|----------------------------------------------------------|-------|---------------|
| _positionAGL | Position in format PositionAGL.                          | ARRAY | Required      |
| _objects     | Objects to sort.                                         | ARRAY | Required      |
| _order       | Sorting order, true for ascending, false for descending. | BOOL  | Required      |

**Returns**

Array of sorted objects \<ARRAY\>

**Example**
```sqf
[ASLtoAGL getPosASL player, [unit1]] call CWR_main_fnc_sortByDistance;
```

### fnc_stringReplace
Author: Colin J.D. Stewart (PixeL_GaMMa); Edited By: DartRuffian

Replaces all occurences of substrings in a given string with a given value.

**Parameters**
| Name     | Description                                  | Type          | Default Value |
|:---------|----------------------------------------------|---------------|---------------|
| _str     | The string to edit.                          | ARRAY         | Required      |
| _find    | The substring(s).                            | ARRAY\|STRING | Required      |
| _replace | The string to replace the substring(s) with. | STRING        | ""            |

**Returns**

The edited string \<STRING\>

**Example**
```sqf
["xxx is awesome, I love xxx!", "xxx", "Arma"] call CWR_main_fnc_stringReplace;
["xxx is awesome, I love yyy!", ["xxx", "yyy"], "Arma"] call CWR_main_fnc_stringReplace;
```

<br><br>

## Chat Wheel
### fnc_openChatWheel
Opens the Chat Wheel menu, but does not populate it with any data.

**Parameters**

None

**Returns**

None

**Example**
```sqf
call CWR_chatwheel_fnc_openChatWheel;
```

### fnc_closeChatWheel
Closes the Chat Wheel menu.

**Parameters**

None

**Returns**

None

**Example**
```sqf
call CWR_chatwheel_fnc_closeChatWheel;
```

### fnc_toggleChatWheel
Opens or closes the Chat Wheel, based on its current state.

**Parameters**

None

**Returns**

True if opened, false otherwise. \<BOOL\>

**Example**
```sqf
call CWR_chatwheel_fnc_openChatWheel;
call CWR_chatwheel_fnc_toggleChatWheel; // Returns false
```

## Messages
### fnc_addMessage
Adds a message to the Chat Wheel menu. An `_order` of -1 will add the message to the end of the list. More specifically, it will give the message an order equal to the number of current elements in the list.

**Parameters**
| Name         | Description                                | Type   | Default Value |
|:-------------|--------------------------------------------|--------|---------------|
| _key         | Unique identifier for the message.         | STRING | Required      |
| _displayName | The name displayed in the Chat Wheel.      | STRING | Required      |
| _message     | The actual message sent, can include tags. | STRING | Required      |
| _order       | The order to sort the message by.          | NUMBER | -1            |
| _overwrite   | Overwrite existing message if present.     | BOOL   | false         |

**Returns**

True on success, false otherwise \<BOOL\>

**Example**
```sqf
["Custom1", "Custom 1", "This is my custom message", 10] call CWR_chatwheel_fnc_addMessage;
["Custom1", "Edited", "This is my custom edited message", 10, true] call CWR_chatwheel_fnc_addMessage;
```

### fnc_removeMessage
Removes a message from the Chat Wheel menu.

**Parameters**
| Name | Description                        | Type   | Default Value |
|:-----|------------------------------------|--------|---------------|
| _key | Unique identifier for the message. | STRING | Required      |

**Returns**

True on success, false otherwise \<BOOL\>

**Example**
```sqf
"Custom1" call CWR_chatwheel_fnc_removeMessage;
```

<br><br>

## Tags
### fnc_processTags
Processes a message for "simple" tags. A simple tag does not require user input and is text replaced with a code output.
E.g. [weapon] is replaced with the displayName of the author's current held weapon.

**Parameters**
| Name     | Description        | Type   | Default Value |
|:---------|--------------------|--------|---------------|
| _author  | Unit               | OBJECT | Required      |
| _message | Message to process | STRING | Required      |

**Returns**

The processed message \<STRING\>

**Example**
```sqf
[player, "A message, optionally with [tags]"] call CWR_chatwheel_fnc_processTags;
```

### fnc_findVoiceTags
Finds and returns all voice line tags in a message. Voice line tags are tags that begin with "vl-". A voice line tag must match the regex pattern: `"\[vl-[A-z0-9]+\]/g"` to be recognized and processed properly.

**Parameters**
| Name     | Description     | Type   | Default Value |
|:---------|-----------------|--------|---------------|
| _message | Message to scan | STRING | Required      |

**Returns**

Array of all voice line tags \<ARRAY\>

**Example**
```sqf
// Returns ["vl-voiceLine", "vl-voiceLine2"]
"[vl-voiceLine]A message[vl-voiceLine2]" call CWR_chatwheel_fnc_findVoiceTags;
```

<br><br>

## Voice Lines
### fnc_canUseVoiceLine
Determines if a unit can use a voice line.

**Parameters**
| Name  | Description | Type   | Default Value |
|:------|-------------|--------|---------------|
| _unit | Unit        | OBJECT | Required      |

**Returns**

True if unit can say a voice line, otherwise false \<BOOL\>

**Example**
```sqf
player call CWR_chatwheel_fnc_canUseVoiceLine;
```

### fnc_useVoiceLine
Plays a voice line from a given unit.

**Parameters**
| Name            | Description                              | Type   | Default Value |
|:----------------|------------------------------------------|--------|---------------|
| _unit           | Unit                                     | OBJECT | Required      |
| _voiceLineClass | Class name from CWR_ChatWheel_VoiceLines | STRING | Required      |

**Returns**

None

**Example**
```sqf
if (player call CWR_ChatWheel_fnc_canUseVoiceLine) then {
    [player, "NeedMedic"] call CWR_ChatWheel_fnc_useVoiceLine;
};
```