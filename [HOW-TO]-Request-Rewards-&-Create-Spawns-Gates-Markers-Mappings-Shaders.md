# 🛠️ Detailed Instructions on Requesting Changes (Gangs / Squads / Groups)

This version is built for **GitHub Issue Tracker**, not forum topics. All change requests are now submitted via **New Issue**.

When creating a new issue, you MUST select the correct category: **Gang/Squad** or **Group**, otherwise your request may be ignored or delayed.

---

When submitting a new request, ensure the following information is included:

* A **picture of your base location** (not required if your base is well known or unchanged for a long time)
* A short description of what is being changed and why
* All code submitted via **Pastebin**

### Change limitations

To prevent spam or constant redesigns, the following cooldowns apply:

Level | Change Frequency
-- | --
1–4 | Once per level
5 | Once every 2 months

---

## 📌 Where to Submit Requests

All organisation reward and base-related requests must be submitted through the **GitHub Issue Tracker**.

➡️ When pressing **New Issue**, choose the correct category:

* **Gang/Squad** – for gangs & squads
* **Group** – for neutral organisations/companies

> ✅ This replaces “Add new gang issue” from the forum. Everything is now GitHub-based.

**Always use Pastebin for code and data submissions** (spawns, map JSON, gates, peds, etc). Shaders may remain as downloadable files.

---

## Creating a Spawn

Below is an example spawn:

```xml
<spawn id="Tuga Thugs" skin="108,109,195" x="2798.73" y="-2456.16" z="13.63" rot="90" weapons="1,1;24,250;27,150;28,450;31,400;34,100;46,1" description="A street fighter gang focussed on making tournaments and beatdown competitions with prizes." r="195" g="74" b="44" restricted="gang,TugaThugs" ganglevelrestriction="1" />
```

### Spawn attributes

* **id** – name of the spawn in the menu
* **skin** – skin IDs separated by commas
* **x, y, z, rot** – spawn position and character rotation
* **weapons** – formatted as `id,ammo;id,ammo;id,ammo`
* **description** – description shown in spawn menu
* **r, g, b** – color for spawn and blip
* **restricted** – must match EXACT gang/group name
* **ganglevelrestriction** – optional (0–5), applies to spawns for higher gang levels

**Disallowed modded skins**:
```
2, 10, 13, 20, 36, 37, 38, 62, 72, 94, 95, 152, 154, 192, 204, 211, 212, 213, 217, 239, 241, 242, 258, 270, 287, 292, 307, 310, 311
```

### Additional details

* You can find skin IDs here:
    * [https://wiki.multitheftauto.com/wiki/All_Skins_Page](https://wiki.multitheftauto.com/wiki/All_Skins_Page)
    * [https://wiki.multitheftauto.com/wiki/Special_Skins_Page](https://wiki.multitheftauto.com/wiki/Special_Skins_Page)
* Coordinates can be obtained by standing at the desired spawn location and using `/getpos` in-game.
* Weapon IDs can be found here: [https://wiki.multitheftauto.com/wiki/Weapons](https://wiki.multitheftauto.com/wiki/Weapons)

**Weapon formatting**:

```lua
id,ammo;id,ammo;id,ammo
```

For example:
```lua
1,1;24,250;27,150;28,450;31,400;34,100;46,1
```

If you are not sure about ammo values, check another organisation with the same level and match their loadout.

---

## Skin Shader

To create a custom skin shader for your organisation, you need to extract the original skin texture, edit it, and then upload it as part of your request.

### Step 1 – Required programs

You will need:

* **TXD Workshop** (to extract the original texture)
* **Any image editor** (Photoshop, GIMP, Paint.NET, etc)

### Step 2 – Finding the correct skin

Locate the numeric skin ID and then find its **model name** on the MTA Wiki. The model name is required to locate the correct TXD file.

### Step 3 – Exporting the texture

1.  Open `gta3.img` in TXD Workshop
2.  Search for `<model>.txd`
3.  Note the **texture name** (this is required later)
4.  Export as **PNG**

### Step 4 – Editing the texture

Open the PNG in your editor, apply your changes and save it.

### Step 5 – Submitting the shader

When submitting the shader request, include:

* The **edited texture file** (hosted externally, link in issue)
* The **texture name** from TXD Workshop
* The **exact spawn name** (case sensitive)
* The **skin model ID**

Shader requests may be denied if:

* They do not fit your group's roleplay
* The file is too large

---

## Spray tag

To create a spray tag for your organisation:

* The spray tag must be **256x256** in **.dds format**
* The **spawn class name** must match your scoreboard name EXACTLY (case sensitive)
* You must include:
    * A **preview image** inside the issue
    * A **download link** to the .dds file

This spray tag will be used while tagging in-game with the new tagging system.

---

## Mapping

Bases are now loaded from **JSON files**. Lua map scripts are no longer accepted.

When your base mapping is finished in MTA Map Editor:

1.  Open the **Map Converter** on **web.saesrpg.uk** and drop in your `.map` file. The converter also accepts an old base `.lua`.
2.  Check the notes under the result. They tell you if anything in the map was skipped.
3.  Download the result using the correct file name:
    * `exterior.json` for everything outside
    * `interior.json` for interiors (the interior and dimension are taken from your map automatically)
    * If you have more than one of either, number the extra files: `exterior2.json`, `interior2.json`, and so on.
4.  In your issue, include:
    * the original `.map` file
    * each JSON file in its own **Pastebin**, with the file name as the paste title
    * download links to any custom textures or shaders used, and which in-game texture each one replaces

File names must be exactly as above, all lowercase. Files with any other name will not be loaded.

### Shader limits for mapping

* Maximum combined resolution: **1024x1024**
* All dimensions must be divisible by 4 (valid: 32, 64, 128, 256, 512, etc)

### Additional restrictions

* Runways are only allowed if relevant to RP
* Bases must reflect the organisation's theme / roleplay
* Invisible walls are not allowed

---

# Gates

Gates now use a **JSON format**. The new system supports multiple and flexible movement configurations.

### Basic Structure

All gate configurations must be saved in a file named **`gates.json`** within your resource folder.

---

## Basic Example

Here's a simple gate configuration with only the essential fields:

```json
[
  {
    "name": "SAM Garage Door",
    "movementTime": 1800,
    "trigger": {
      "position": { "x": 1607.49, "y": 1823.08, "z": 10.82 },
      "size": { "radius": 8.0, "height": 4.0 },
      "restrictions": {
        "classes": ["SAM Chief", "SAM EMS Division", "SAM Air Division"]
      }
    },
    "gates": [
      {
        "model": 2930,
        "closed": { "x": 1605.0, "y": 1823.0, "z": 10.82, "rx": 0, "ry": 0, "rz": 90 },
        "open": { "x": 1605.0, "y": 1823.0, "z": 13.5, "rx": 0, "ry": 0, "rz": 90 }
      }
    ]
  }
]
```

---

## Full Example (All Attributes)

Here's a complete gate configuration showing all available attributes:

```json
[
  {
    "name": "S.W.A.T. Headquarters Main Entrance",
    "interior": 0,
    "dimension": 5,
    "movementTime": 3000,
    "trigger": {
      "position": { "x": 2426.0, "y": 2472.4, "z": 17.37 },
      "size": { "radius": 15.0, "height": 6.0 },
      "restrictions": {
        "classes": ["S.W.A.T. Officer", "S.W.A.T. Operator"],
        "teams": ["Official Squads"],
        "groups": ["admin", "gm"]
      }
    },
    "gates": [
      {
        "model": 980,
        "shader": ":base_SWAT/images/gate_left.dds",
        "closed": { "x": 2420.0, "y": 2472.0, "z": 17.37, "rx": 0, "ry": 0, "rz": 0 },
        "open": { "x": 2415.0, "y": 2472.0, "z": 17.37, "rx": 0, "ry": 0, "rz": 0 },
        "frozen": true,
        "breakable": false
      },
      {
        "model": 980,
        "shader": ":base_SWAT/images/gate_right.dds",
        "closed": { "x": 2432.0, "y": 2472.0, "z": 17.37, "rx": 0, "ry": 0, "rz": 180 },
        "open": { "x": 2437.0, "y": 2472.0, "z": 17.37, "rx": 0, "ry": 0, "rz": 180 },
        "frozen": true,
        "breakable": false
      }
    ]
  }
]
```

---

## Important Notes

* **File name must be exactly** `gates.json`
* If no restrictions are specified, the gate will open for everyone
* **Shader format**: Must use the pattern `:base_[organisation]/images/filename.dds`
  * Example: `":base_SWAT/images/gate.dds"`
  * Example: `":base_CLO/images/barrier.dds"`

---

<details>
<summary><strong>Advanced Movement Configuration</strong></summary>

## Using Movement Delta Instead of Open Position

Instead of specifying both `closed` and `open` positions, you can use a **movement delta** to define relative movement. This is useful when you want to specify how far the gate moves rather than its exact final position.

```json
[
  {
    "name": "Lightning World Sports Sliding Gate",
    "movementTime": 2500,
    "trigger": {
      "position": { "x": 924.53, "y": 1738.14, "z": 14.56 },
      "size": { "radius": 12.0, "height": 5.0 },
      "restrictions": {
        "classes": ["L.W.S. HR Staff Member", "L.W.S. Prestige Member"]
      }
    },
    "gates": [
      {
        "model": 2930,
        "closed": { "x": 924.5, "y": 1735.0, "z": 14.56, "rx": 0, "ry": 0, "rz": 0 },
        "movement": { "x": 0, "y": -8.0, "z": 0, "rx": 0, "ry": 0, "rz": 0 }
      }
    ]
  }
]
```

**How it works:**
* **movement** – Defines how much the gate moves from its closed position
  * **x, y, z** – Position offset (the gate will move by these amounts)
  * **rx, ry, rz** – Rotation offset in degrees
* When using `movement`, do **not** include `open` - the system calculates it automatically
* In the example above, the gate slides 8 units in the negative Y direction when opening

</details>

---

<details>
<summary><strong>Movement Time Overrides</strong></summary>

## Movement Time Overrides

You can set different movement speeds for specific classes, teams, or groups using `movementOverrides`. This allows certain restrictions to have gates open faster than regular members.

```json
[
  {
    "name": "All Load Trucking HQ Gate",
    "movementTime": 3000,
    "movementOverrides": [
      {
        "restrictions": {
          "classes": ["All Load Trucking HQ", "All Load Trucking Brass"]
        },
        "movementTimeOverride": 1000
      },
      {
        "restrictions": {
          "teams": ["All Load Trucking"]
        },
        "movementTimeOverride": 2000
      }
    ],
    "trigger": {
      "position": { "x": 1464.52, "y": 2200.94, "z": 11.05 },
      "size": { "radius": 10.0, "height": 4.0 },
      "restrictions": {
        "classes": ["All Load Trucking", "All Load Trucking HQ", "All Load Trucking Brass", "ALT Probationary"],
        "teams": ["All Load Trucking"]
      }
    },
    "gates": [
      {
        "model": 969,
        "shader": ":base_ALT/images/security_barrier.dds",
        "closed": { "x": 1464.5, "y": 2195.0, "z": 11.05, "rx": 0, "ry": 0, "rz": 90 },
        "open": { "x": 1464.5, "y": 2195.0, "z": 11.05, "rx": 0, "ry": 90, "rz": 90 }
      }
    ]
  }
]
```

**How it works:**
* All Load Trucking HQ & Brass members: gate opens in **1000ms** (1 second) - fastest
* All Load Trucking team members: gate opens in **2000ms** (2 seconds)
* ALT Probationary members: gate opens in **3000ms** (3 seconds) - default
* The **fastest** applicable time will be used if a player matches multiple overrides

**Structure:**
* `movementOverrides` is an array of objects
* Each override contains:
  * **restrictions** – Same format as trigger restrictions (classes, teams, groups)
  * **movementTimeOverride** – Movement time in milliseconds for matching players

</details>

---

## Warp Markers

Warp markers are used to move players between interiors or locations.

### Basic format

```xml
<interior restriction="team,ExampleGang" name="ExampleEntrance">
    <entry pos="x,y,z" rotation="rot" int="0" dim="0" />
    <exit pos="x,y,z" rotation="rot" int="interiorID" dim="dimensionID" />
</interior>
```

### Requirements

* `name` must always be present
* `restriction` is optional
* `entry` is the outside marker
* `exit` is the inside marker (or secondary warp)
* `int` and `dim` values must match the interior mapping

---

## Peds

Base NPCs can be added to populate your base.

### Example format

```lua
{model = 246, x = 402.79, y = -1871.59, z = 8.30, rot = 180, animBlock = "STRIP", animName = "STR_Loop_A", dim = 0, int = 0, weapon = 24, class = "ExampleGang"},
```

### Parameters

* `model` – Ped skin ID
* `x,y,z,rot` – Ped location and facing direction
* `animBlock` + `animName` – animation used
* `dim` & `int` – dimension and interior
* `weapon` – optional
* `class` – optional, used if you want shader applied

---

## Vehicle Wrap

To request a gang/squad vehicle wrap:

* Submit via the wrap tracker: [WRAP TRACKER](https://github.com/saesrpg/vehicle-wraps)

### Requirements

* Must match the gang's role / identity
* Must be realistic and not overly complex
* Logos must represent a *legal* brand or organisation

Wrap requests without GM confirmation may be denied.