# Custom Outfits

<!-- With the release of `0.1.0: New Beginnings`, the mod featured an outfit system. -->
Remember that Sayori needs to bring up the outfit system as a topic before you can use it.

## Making New Wearables

A "wearable" is any single item of clothing Sayori can wear in one of her 'slots'.

Any piece of custom clothing has two portions:
- **Wearable definition**: A single `.json` file that describes the clothing so it can be registered and loaded in the game.
- **Wearable assets**: The `.png` files containing the graphics for the item. An item must have assets for every pose Sayori has.

### Wearable Definition File

The definition file is a `.json` file that describes a piece of clothing. It **must** be placed in the `game/mod_assets/sayori/sitting/jsons/` directory.

The file **must** include:

- `reference_name`: A unique internal name for the clothing (e.g., `myname_cool_shirt`). This **cannot** use the `fae_` prefix and must not be changed after release.
- `display_name`: The name for the clothing that appears in-game.
- `unlocked`: Whether this clothing is unlocked by default. This should almost always be `true`.
- `category`: Defines what slot the clothing uses. It **must** be one of the following:
    - `hairstyle`
    - `eyewear`
    - `accessory`
    - `clothes`
    - `headgear`
    - `necklace`

**The `.json` filename must be the same as its `reference_name`**. For example, a wearable with `reference_name: "nathan_test_headphones"` must be in a file named `nathan_test_headphones.json`.

#### Example Wearable Definition

`game/mod_assets/sayori/sitting/jsons/nathan_test_headphones.json`:
```json
{
    "reference_name": "nathan_test_headphones",
    "display_name": "Nathan's Test Headphones",
    "unlocked": true,
    "category": "accessory"
}
```

### Wearable Assets

These are the images the player will see. They must be 1280x720 `.png` files. The folder structure is very specific.

#### Asset Folder Structure

The general path for assets is: `game/mod_assets/sayori/sitting/[folder]/[reference_name]/[asset_name].png`

The `[folder]` and `[asset_name].png` change based on the category:

- **For `clothes`:**
  - `body/[reference_name]/1.png`
  - `arms/[reference_name]/back-arm.png`

- **For `hairstyle`:**
  - `hair/[reference_name]/a.png`

- **For `eyewear`, `accessory`, `headgear`, `necklace`:**
  - `[category]/[reference_name]/sitting.png` (e.g., `accessory/nathan_test_headphones/sitting.png`)

#### Example Full Structure

This example shows a custom accessory and its definition file.

```
game/
└── mod_assets/
    └── sayori/
        └── sitting/
            ├── jsons/
            │   └── nathan_test_headphones.json
            └── accessory/
                └── nathan_test_headphones/
                    └── sitting.png
```

---

## Creating New Custom Outfits

An outfit is a complete combination of wearables that Sayori can be asked to wear.

### Outfit Definition File

This is a `.json` file that defines an outfit by combining existing wearables. It must be placed in the `game/mod_assets/sayori/sitting/jsons/` directory.

The file **must** include:

- `reference_name`: A unique internal name for the outfit.
- `display_name`: The name of the outfit shown in-game.
- `unlocked`: Should be `true`.
- `clothes`: The `reference_name` of a `clothes` wearable.
- `hairstyle`: The `reference_name` of a `hairstyle` wearable.

The following are **optional**:

- `eyewear`
- `accessory`
- `headgear`
- `necklace`

#### Example Outfit Definition

`game/mod_assets/sayori/sitting/jsons/nathan_test_outfit.json`:
```json
{
    "reference_name": "nathan_test_outfit",
    "display_name": "Nathan's Example Outfit",
    "unlocked": true,
    "clothes": "fae_hoodie",
    "hairstyle": "fae_bow",
    "accessory": "nathan_test_headphones"
}
```