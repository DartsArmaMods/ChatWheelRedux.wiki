# Functions Library

A library for all *public* Chat Wheel Redux functions. Whether a function is public or not is denoted in the function header. Private functions can still be used, but could have their behavior changed or removed without warning.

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

True if opened, false otherwise.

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

True on success, false otherwise <BOOL>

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

True on success, false otherwise <BOOL>

**Example**
```sqf
"Custom1" call CWR_chatwheel_fnc_removeMessage;
```

## Voice Lines
### fnc_canUseVoiceLine
Determines if a unit can use a voice line.

**Parameters**
| Name  | Description | Type   | Default Value |
|:------|-------------|--------|---------------|
| _unit | Unit        | OBJECT | Required      |

**Returns**

True if unit can say a voice line, otherwise false <BOOL>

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