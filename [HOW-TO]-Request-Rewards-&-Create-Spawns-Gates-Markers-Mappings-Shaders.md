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

**Always use Pastebin for code submissions** (spawns, maps, gates, peds, etc). Shaders may remain as downloadable files.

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

When your base mapping is finished in MTA Map Editor:

1.  Convert your `.map` file to `.lua` using the converter on **web.saesrpg.uk**
2.  Upload the `.map` file together with the generated `.lua`
3.  Place the `.lua` content inside **Pastebin**
4.  Include download links to any custom textures or shaders used

### Shader limits for mapping

* Maximum combined resolution: **1024x1024**
* All dimensions must be divisible by 4 (valid: 32, 64, 128, 256, 512, etc)

### Additional restrictions

* Runways are only allowed if relevant to RP
* Bases must reflect the organisation's theme / roleplay
* Invisible walls are not allowed

---

## Gates

Gates consist of two parts: a **trigger** (the detection area) and the **gate object** (the moving object).

### What you must include

* The trigger position (x, y, z)
* Trigger height & radius
* The allowed classes
* The starting and ending position of the gate
* The object model ID

### Common format

```xml
<trigger x="..." y="..." z="..." height="..." radius="..." movetime="..." allowed="class,ExampleGang">
    <gate object="MODEL_ID" shader="example.dds" pos="x,y,z,rx,ry,rz" start="x,y,z,rx,ry,rz" finish="x,y,z,rx,ry,rz" />
</trigger>
```

### Notes

* If the gate is inside an interior, add `interior=""` and `dimension=""`
* Multiple gates can be linked to the same trigger
* Rotation changes are handled via `start/finish`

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