Item file: base if the sign has a traffic rule associated with it; aux otherwise.

## Structure

### `struct kdop_item`
See [[kDOP item]].

Flags I know about are:

Bit 24: Follow road direction  
Bit 26: Water reflection  
Bit 27: Ignore cut planes

### `token sign_model`
Unit name of the sign model as defined in `/def/world/sign.sii`.

### `u64 node_uid`
UID of the node of the item.

### `token sign_look`
### `token sign_variant`
Self-explanatory.

### `u8 board count`
### `array_struct sign_boards`
For legacy navigation signs: boards on the sign.
AFAIK, this is either 0 or 3, even if it has 1 or 2 boards.

See [[Sign board struct]].

### `string override_template`
For template signs, this is the name of the template, as defined in `/def/sign/templates.sii`. This is not a token, but the full unit name as string, e.g. `"sign_templ.it_51"`.

### `struct sign_override`
Changed attributes of the template, such as the text content or position of an element. Only exists in the file if the above `override_template` is not empty.

#### `u32 item_count`
#### `array_struct items`
Override items. See [[Sign override struct]].
