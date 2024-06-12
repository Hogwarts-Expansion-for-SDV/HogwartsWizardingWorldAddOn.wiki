End users (players) only need to install the add-on and play.

For modders from the Hogwarts Expansion Team, this is how to integrate this add-on and the Content Patcher main mod.

# The InternalSettings File
In the main folder of the Content Patcher mod, there's an AddOnSettings.json file (or similar) that edits `Mods/HogwartsET.AddOn.Hogwarts/InternalSettings`. (If the add-on's ModId ever changes, this path will have to be updated). The entries it edits are:
## ModId
Example: 
```json
"ModId": "{{ModId}}"
```

Should always have the value `{{ModId}}`. If it says anything else, or if it's missing, the add-on will not work.

## FeatureToggles
Example:
```json
"FeatureToggles": {
  "CategoryRenaming": true,
  "CategoryRecolor": false
}
```
This toggles each feature of the add-on on and off. It's meant as a last-ditch measure in case one of the features breaks and there's no one around to fix it; just like a ship's compartmentation, this cuts off all code related to the broken feature and allows the rest of the add-on to keep working.

Available values are `true` (turned on) and `false` (turned off). If an available toggle isn't included in the CP mod, it'll default to false. In the example above, every feature other than category renaming is turned off.

### Toggles
Note - Items not added by the CP mod will be ignored by the add-on!
* `CategoryRenaming` - The mod will rename an item's category according to the rules defined in EditCategories (see below)
* `CategoryRecolor` - The mod will recolor an item's category according to the rules defined in EditCategories (see below)
* `WarpTotems` - The mod will make the warp totem items defined in WarpTotems (see below) functional.

## EditCategories

Example:
```jsonc
"EditCategories": {
  "ByCategory": {
    "-4": {
      // information here (see below)
    },
    "-20": {
      // information here
    }
  },
  "ByContextTag": {
    "{{ModId}}_ContextTag1": {
      // information here (see below)
    },
    "{{ModId}}_AnotherContextTag": {
      // information here
    }
  }
}
```

> Category editing applies to objects in `Data/Objects`. Items that aren't exactly objects, like furniture, clothing, or weapons, might not work as expected. If you've tried to rename or recolor one of these and it didn't work, you need to ask a developer to code this feature in. Recoloring and renaming are handled separately, so let them know which you want. Currently, the following special categories are supported:
> * -98 (Melee Weapons): Renaming

EditCategories is divided in two entries: ByCategory and ByContextTag. There is a third way to edit a category's display, CustomFields.

The priority is Custom Fields > Context Tags > Category ID.
> An object with CustomFields will have its category renamed according to the field no matter what context tags or category ID it has. An object with a context tag found in ByContextTag will have its category renamed according to that rule no matter what category ID it has. An object with a category ID found in ByCategory will only have its category renamed according to that rules if it doesn't have the needed CustomFields and doesn't include any context tags found in ByContextTag.

### ByCategory
Example:
```jsonc
"ByCategory": {
  "-4": {
    "Name": "{{i18n: categorynames.fish}}",
    "Color": [0, 100, 255]
  },
  "-5": {
    "Name": "{{i18n: categorynames.fish}}"
  },
  "-6": {
    "Color": [255]
  }
}
```
Every entry under `ByCategory` should be called that category's numerical ID, as seen in Data/Objects or [in the wiki](https://stardewvalleywiki.com/Modding:Items#Categories).

Entries under `ByCategory` can have two fields: `Name` and `Color`. They can also have both. These fields work the same as in ByContextTag.


### ByContextTag
Example:
```jsonc
"ByContextTag": {
  "{{ModId}}_BertieBottsBeans": {
    "Priority": 1,
    "Name": "{{i18n: categorynames.beans}}",
    "Color": [0, 100, 255]
  },
  "book_item": {
    "Name": "{{i18n: categorynames.book}}"
  },
  "color_gray": {
    "Color": [125]
  },
  "prehistoric_item": {
    "Priority": 999,
    "Name": "{{i18n: categorynames.prehistoric}}"
  },
  "counts_as_fish_catch": {
    "Priority": 9,
    "Name": "",
    "Color": [-1]
  }
}
```

Every entry under `ByContextTag` should have the same name as the context tag an item has to include to have their category edited. In the above example, every item **added by the CP mod** with the context tag color_gray will have a gray category name. Items added by other mods or by the base game won't have their categories recolored.

Entries under `ByContextTag` can have three fields: `Priority`, `Name` and `Color`.

#### Priority
`Priority` determines which context tag's field will be used when editing an item that has more than one context tag included in the rules. The add-on will overwrite fields from lower priority tags with fields from higher priority tags. If the highest-priority tag doesn't have both `Name` and `Color` fields, it'll use fields from lower-priority tags whenever possible. When omitted, `Priority` defaults to 0.
>In the above example, if an item has both `color_gray` and `{{ModId}}_BertieBottsBeans` as context tags, its category's color will be `[0, 100, 255]`, because `{{ModId}}_BertieBottsBeans` has a higher priority. If it has both `prehistoric_item` and `{{ModId}}_BertieBottsBeans`, its category's name will be `prehistoric_item`'s, but, since `prehistoric_item` has no color, its color will be `{{ModId}}_BertieBottsBeans`'s color.

#### Name
`Name` is a string with the display name of that category; it should be an i18n token to ensure the mod can be translated. This is what will be written under the item's name once the player inspects it. To make it use the default category name without any editing no matter what other context tags of lower priorities it has, set it to `""` (this is useless for `ByCategory` entries).
>In the above example, an item with both `book_item` and `counts_as_fish_catch` will have its default category display name instead of `categorynames.book`.

#### Color
`Color` is an RGB list of whole numbers between 0 and 255. This list usually has three values: [Red, Green, Blue]. It can also have only one number, for grayscale colors (`"Color": [100]` is the same as `"Color": [100, 100, 100]`). This is the color of the category shown under the item's name once the player inspects it. To make it use the default category color without any editing no matter what other context tags of lower priorities it has, set it to `[-1]` (this is useless for `ByCategory` entries).
>In the above example, an item with both `{{ModId}}_BertieBottsBeans` and `counts_as_fish_catch` will have its default category color instead of `[0, 100, 255]`.

### CustomFields
Individual items can have their category name and/or color edited by adding a custom field:
```jsonc
"{{ModID}}_ExampleItem": {
  "Name": "Example",
  "DisplayName": "{{i18n: example.name}}",
  // etc
  "CustomFields": {
    "{{ModId}}/CategoryName": "{{i18n: example.category.name}}",
    "{{ModId}}/CategoryColor": "0, 163, 16"
  }
}
```
Create a `{{ModId}}/CategoryName` field to change that specific item's category display name. Create a `{{ModId}}/CategoryColor` field to change that specific item's category display color. It works like `ByCategory` or `ByContextTag` colors, except it's not a list (not surrounded by brackets). Custom fields will override any tag or category rules.

## WarpTotems
Example:
```json
"WarpTotems": {
  "{{ModId}}_HogsmeadeWarpTotem": {
    "MapName": "{{ModId}}_HogsmeadeVillage",
    "X": 12,
    "Y": 121,
    "Color": [0, 120, 255]
  }
}
```

Each entry in WarpTotems must have the same name as the warp totem's item ID. Like everything else in this add-on, this only works on items added by the CP mod.

`MapName` is where the player will be warped to once they use the totem. This is required.

`X` and `Y` are the coordinates (in tiles, as usual) in MapName the player should be warped to when they use the totem. Both default to 0.

`Color` works like `ByContextTag`'s color: a `[RedValue, GreenValue, BlueValue]` value, or a `[GrayscaleValue]` value equivalent to `[GrayscaleValue, GrayscaleValue, GrayscaleValue]`. Whenever a player uses a warp totem, the screen is painted in a specific color; that's what `Color` determines. Defaults to red.