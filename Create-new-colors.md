# How to create new colors? (1.16+ example)

## Example of solid color.
```yaml
Colors: #Don't copy this line
  #You can create colors here. Make sure color identifiers are UNIQUE.
  #If none is selected as default. First one will be selected.
  #Remember to copy the same folder in all servers in order to keep the same color.
  red:
    Color: "&c"
    #Should this color be default? Remember only one color can have "Default" option enabled.
    Default: true
    #Permission required for default color is always the same as "Permissions.Ranked" in config.yml
    Permission: "none"
    #Slot in GUI?
    Slot: 10
    Items:
      Locked:
        #Support CUSTOM_HEAD (Texture must be specified)
        #Support durability for legacy versions "INK_SAC:1" for red dye.
        Material: "RED_DYE"
        #Only if material is CUSTOM_HEAD
        Texture: "ewogICJ0aW1lc3RhbXAiIDogMTU5NDQ0NjkyMDI5NiwKICAicHJvZmlsZUlkIiA6ICJlMWMxYTE5NDdlODY0MTRmODZiYjQyZDgyYTIxY2ZiOCIsCiAgInByb2ZpbGVOYW1lIiA6ICJBbG9uc29BbGlhZ2EiLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMTY4YWE3NGNjODg1NzgwNjBkMGZlM2JkOTA4YjM0ZjY5ZjEyZTA3ZjFmODljNWRkYzE1ZTZiZjYwZjA0Y2NjNiIKICAgIH0KICB9Cn0="
        #Supported only on 1.14+
        Custom-mode-data: 0
        Displayname: "&cRed Rank Color"
        Lore:
        - "&7The default color for &bMVP{DEFAULT}+&7."
        - ""
        - "&cRequires &bMVP{DEFAULT}+"
      Unlocked:
        Material: "RED_DYE"
        Texture: "ewogICJ0aW1lc3RhbXAiIDogMTU5NDQ0NjkyMDI5NiwKICAicHJvZmlsZUlkIiA6ICJlMWMxYTE5NDdlODY0MTRmODZiYjQyZDgyYTIxY2ZiOCIsCiAgInByb2ZpbGVOYW1lIiA6ICJBbG9uc29BbGlhZ2EiLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMTY4YWE3NGNjODg1NzgwNjBkMGZlM2JkOTA4YjM0ZjY5ZjEyZTA3ZjFmODljNWRkYzE1ZTZiZjYwZjA0Y2NjNiIKICAgIH0KICB9Cn0="
        Custom-mode-data: 0
        Displayname: "&aRed Rank Color"
        Lore:
        - "&7The default color for &bMVP{DEFAULT}+&7."
        - ""
        - "&eClick to select!"
      Selected:
        Material: "RED_DYE"
        Texture: "ewogICJ0aW1lc3RhbXAiIDogMTU5NDQ0NjkyMDI5NiwKICAicHJvZmlsZUlkIiA6ICJlMWMxYTE5NDdlODY0MTRmODZiYjQyZDgyYTIxY2ZiOCIsCiAgInByb2ZpbGVOYW1lIiA6ICJBbG9uc29BbGlhZ2EiLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMTY4YWE3NGNjODg1NzgwNjBkMGZlM2JkOTA4YjM0ZjY5ZjEyZTA3ZjFmODljNWRkYzE1ZTZiZjYwZjA0Y2NjNiIKICAgIH0KICB9Cn0="
        Custom-mode-data: 0
        Glow: true
        Displayname: "&aRed Rank Color"
        Lore:
        - "&7The default color for &bMVP{DEFAULT}+&7."
        - ""
        - "&aCurrently selected!"
    Messages:
      Locked: "&cYou haven't unlocked (or claimed) that yet!"
      Selected: "&aSelected! Your rank looks like this now: &bMVP{COLOR}+&b!"
      Already-selected: "&cYou already have that selected!"
```
## Example of gradient color.
```yaml

```