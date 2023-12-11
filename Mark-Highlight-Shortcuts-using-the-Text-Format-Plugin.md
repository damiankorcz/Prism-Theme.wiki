This guide was originally provided by [@ShahriarKh](https://github.com/damiankorcz/Prism-Theme/issues/149).

# 🤔 How do I set this up?
1. Install and enable the [Obsidian Text Format](https://github.com/Benature/obsidian-text-format) plugin via Obsidian's Community Plugins store.
2. Use one of the following `.json` files for the list of mark styles options:
- [Basic (Recommended for best cross theme compatibility / Uses the options set in Style Settings)](https://github.com/damiankorcz/Prism-Theme/blob/main/assets/docs/Mark%20Highlights%20for%20Text%20Format%20-%20Basic.json)
- [All Available Options (Ability to select different visual and text styles for each colour)](https://github.com/damiankorcz/Prism-Theme/blob/main/assets/docs/Mark%20Highlights%20for%20Text%20Format%20-%20All.json)

3. Open `.obsidian/plugins/obsidian-text-format/data.json` and add the styles:
```json
{
  ...other options
  "wrapperList": [
    {
      "name": "Mark: Accent - Default - Default Text",
      "prefix": "<mark class=\" mark-default mark-text-default\">",
      "suffix": "</mark>"
    },
    {
      "name": "Mark: Accent - Border and Filled - Colored Text",
      "prefix": "<mark class=\" mark-borderandfilled mark-text-color\">",
      "suffix": "</mark>"
    },
    {
      "name": "Mark: Red - Default - Colored Text",
      "prefix": "<mark class=\"red mark-default mark-text-color\">",
      "suffix": "</mark>"
    },
    ...
]
}
```
**Note:** If the `data.json` file isn't there, go to Obsidian -> Settings -> `Text Format` tab under `Community plugins` in the sidebar -> Toggle one of the options On/Off which should cause the plugin to generate the `data.json` file.

4. 🛩 Restart Obsidian and Enjoy! You should now be able to find each option using the Command Palette.

https://github.com/damiankorcz/Prism-Theme/assets/7290097/07c57398-fd41-41ec-a6ff-641f28d847bc


