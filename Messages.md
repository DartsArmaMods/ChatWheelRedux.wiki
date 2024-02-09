# Messages
*requires CWR v1.4.0.1 or later*

After the Chat Wheel Redux rewrite, messages have been moved to being defined in config. This allows multiple mods to add, edit, or remove messages much easier without the need to edit the scripts from CWR itself and re-upload them.

Messages are able to contain either simple or complex tags. Simple tags are special phrases wrapped in [brackets] that are replaced by the return value of a code statement defined in the tag's config class. Complex tags are tags that have a list of options that a user can select from, which then replace the tag in the message's content.


## Usage
Messages are defined in the `CWR_ChatWheel_Messages` root class. A message's config is made up of three properties, the name displayed in the Chat Wheel, the actual message that gets processed and sent, and the order that the message will appear in the list. These messages are stored to a HashMap that is saved to the `CWR_ChatWheel_messages` variable in uiNamespace upon Pre-Start.

## Config
See [CWR_ChatWheel_Messages.hpp](https://github.com/Dart-Armory/ChatWheel-Redux/blob/rewrite/addons/chatwheel/CWR_ChatWheel_Messages.hpp).
```cpp
class CWR_ChatWheel_Messages {
    class NeedMedic {
        displayName = "Call Medic";
        message = "[vl-NeedMedic]I need a medic!"; // Example of a voice line tag
        order = 0;
    };
};
```

## Script
Messages can also be added or removed post game launch using the [CWR_ChatWheel_fnc_addMessage](https://github.com/Dart-Armory/ChatWheel-Redux/blob/rewrite/addons/chatwheel/functions/fnc_addMessage.sqf) and [CWR_ChatWheel_fnc_removeMessage](https://github.com/Dart-Armory/ChatWheel-Redux/blob/rewrite/addons/chatwheel/functions/fnc_removeMessage.sqf) functions.

## Functions
These functions will be later moved to the Functions Library page once completed.

### fnc_addMessage
**Parameters**
- `_key`  Unique identifier for the message. <STRING>
- `_displayName`  The name displayed in the Chat Wheel. <STRING>
- `_message` The actual message sent, can include tags. <STRING>
- `_order` The order to sort the message by (optional, default: -1 will put message at the end of the list). <NUMBER>
- `_overwrite` Overwrite existing message if it exists (optional, default: false) <BOOL>

**Returns**

True on success, false otherwise <BOOL>

### fnc_removeMessage
**Parameters**
- `_key`  Unique identifier. <STRING>

**Returns**

True on success, false otherwise <BOOL>