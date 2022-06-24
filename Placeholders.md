## Placeholders
Available placeholders for PlaceholdersAPI.
### %alonsoplus_developer%
Returns plugin developer.\
**Example:** AlonsoAliaga
### %alonsoplus_version%
Returns plugin version.\
**Example:** 0.1-BETA
### %alonsoplus_rank_prefix%
Returns player's rank based on ranked permission and color selected.\
**Example:** §bMVP§c+
### %alonsoplus_color%
Returns player's selected color. If player is not ranked, it returns empty string.\
**Example:** §c or empty string
### %alonsoplus_color_identifier%
Returns player's selected color identifier. If player is not ranked, it returns default color.\
**Example:** red or default
### %alonsoplus_color_TEXT% (🔰 Added in 0.6-BETA-PRO)
Returns player's selected color. If player is not ranked or not loaded, it returns TEXT specified.\
Remember to use only color codes, NOT WORDS. Output text is **NOT** color parsed.\
**Example:** %alonsoplus_color_&8%\
**Output:** &a (if player is ranked and has a color selected) or &8 (because you specified &8)
### %alonsoplus_color_parse_TEXT% (🔰 Added in 0.6-BETA-PRO)
Returns player's selected color. If player is not ranked or not loaded, it returns TEXT specified.\
Remember to use only color codes, NOT WORDS. Output text is color parsed.\
**Example:** %alonsoplus_color_parse_&8%\
**Output:** §a (if player is ranked and has a color selected) or §8 (because you specified &8)
### %alonsoplus_custom_IDENTIFIER% (🔰 Added in 0.6-BETA-PRO)
Similar to %alonsoplus_rank_prefix%, **however**, this allows you to create add **more placeholders** to parse.\
Remember to use this option you MUST enable it in _**"Placeholders.Custom.Enabled"**_ in config.yml file.\
This is an extra option in case you want to replace the color in more than one variable.\
💠 **When or how to use this?**\
Read [this page](https://github.com/AlonsoAliaga/AlonsoPlus/wiki/Create-custom-placeholders) for more information.\
**Example:** %alonsoplus_custom_another_prefix% (This is a default identifier)\
**Output:** §bMVP§c+ (or however it's configured)