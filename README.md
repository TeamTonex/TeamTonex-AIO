<p align="center">
  <img src="assets/logo.png" width="120" alt="TeamTonex AIO logo">
</p>

<h1 align="center">TeamTonex AIO: free FiveM clothing creator, MLO interior builder, vehicle editor and mod converter</h1>

<p align="center">
  One free Windows program for FiveM servers. Make custom clothing, EUP-style uniforms, backpacks and vests, build MLO interiors and housing shells, put your own letters on the Vinewood sign, edit cars and add emergency lights, and turn gta5-mods.com downloads into FiveM resources.
</p>

<p align="center">
  <b>New in 1.6:</b> the Interiors tab. Draw rooms, furnish them with the game's own props and export an MLO or a shell. <a href="CHANGELOG.md">See what changed</a>
</p>

<p align="center">
  <a href="https://github.com/TeamTonex/TeamTonex-AIO/releases/latest"><b>Download the latest version</b></a>
  &nbsp;·&nbsp;
  <a href="https://teamtonex.github.io/TeamTonex-AIO/">Website</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/TeamTonex/TeamTonex-AIO/discussions">Questions</a>
</p>

<p align="center">
  <img src="assets/screens/fivem-clothing-creator.jpg" width="820" alt="TeamTonex AIO clothing creator: a FiveM denim jacket painted with a gradient on the male freemode body">
</p>

---

## What it does

| Tab | What you make |
|---|---|
| **Bags** | Custom backpacks and bags for FiveM, from the game's own, from a clothing pack, from scratch or from a photo |
| **Clothing** | Tops, pants, masks, shoes and accessories, painted in layers and reshaped: uniforms, gang colours, server merch |
| **Vests** | Vests with pouches, for police and EUP-style outfits |
| **Sign** | Your own letters and logo on the real Vinewood hill, day and night |
| **Vehicles** | A FiveM vehicle editor: parts, rims, badges, paint and liveries, body shape, handling, sirens and LED lightbars |
| **Interiors** | MLO interiors and housing shells: rooms, stairs, doors that open, furniture, lights, put into a building of the game or anywhere on the map |
| **Mods** | Any gta5-mods.com mod, RPF or .oiv turned into a FiveM resource |

Every tab exports a ready FiveM resource. Drop it into your server's `resources` folder and add `ensure name` to `server.cfg`. It works with QBCore, Qbox, ESX and standalone servers.

### FiveM clothing creator

- Pick any piece from your own copy of GTA V for the male or female freemode body, or import a clothing pack you downloaded.
- Paint in layers: colour, gradient, pattern, images, text and drawing, then see it on the body in 3D.
- Fabrics that look real: denim, leather, knit, satin, puffer, tactical nylon and more, with worn edges, stains and stitched seams.
- Check it in a studio, in sunshine, at sunset or at night, and save a picture of it with a see-through background.
- Reshape pieces, cut sleeves, or make bags and vests from scratch.
- Export a streamed clothing resource with the names FiveM expects, ready for your clothing menu.

### Vinewood sign

<p align="center">
  <img src="assets/screens/fivem-vinewood-sign-editor.jpg" width="820" alt="Custom Vinewood sign for FiveM: MY SERVER letters on the real Vinewood hill read from GTA V">
</p>

- Your server's name, a second line and a logo, shown on the real hill read from your own game.
- Move, size and tilt every part, check it at night and from the city, then export it as a map resource.

### Vehicles and emergency lights

<p align="center">
  <img src="assets/screens/fivem-vehicle-editor-police-lights.jpg" width="820" alt="FiveM vehicle editor: a car with a police roof bar, grille lights and rear lights flashing red and blue">
</p>

- Paint from the game's own colours, rims, window tint, underglow, badges and body kits, and a livery over the whole car.
- Pick colours and a flash, then a ready set: patrol, interceptor, unmarked, detective, fire, tow.
- Or draw a line on the car and pick one of the light sets made to fit it, with a live preview.
- LED strips and lightbars bend with the body. Choose the pattern (split, sweep, centre out and more) and how many flashes each side gets.
- Cars without siren bones get them added, so any car can carry sirens.

### FiveM MLO and shell builder

<p align="center">
  <img src="assets/screens/fivem-mlo-interior-builder.jpg" width="820" alt="FiveM MLO builder: a furnished bar interior at night with coloured lights, drawn on a plan and shown in 3D">
</p>

- Draw rooms on a plan and see them in 3D: L, T, U and round rooms, floors, a basement, stairs, slanting ceilings and columns.
- Start from a ready interior (apartment, office, police station, clinic, shop, bar, garage and more) or from one empty room.
- Doors, windows and garage doors. Doors can be the game's own and open, or lock with E for certain jobs.
- Furnish with the game's own props and ready furniture sets, and light the rooms with ready looks for day and night.
- Click a building on the real map to put the front door in its wall. The export opens the wall and its collision for you.
- Export a walk-in interior (MLO) or a shell for your housing script. The files are read back and checked before you put them on a server.

### gta5-mods to FiveM converter

<p align="center">
  <img src="assets/screens/gta5-mods-to-fivem-converter.jpg" width="820" alt="A mod converted to a FiveM resource, with streamed files, data files and the cars found in it">
</p>

- Paste a gta5-mods.com link, click Download on the page that opens, and the mod is converted as soon as it arrives. A file you downloaded earlier works too: .zip, .rar, .7z, .oiv or .rpf.
- Cars, weapons, clothing, peds, maps, sounds and textures. Every RPF archive inside is unpacked and sorted into `stream` and `data` with the right `data_file` lines.
- Cars get a name in game and ready lines for QBCore, Qbox and ESX. When a car comes as Add-On and Replace, only the Add-On is used.
- Big textures are made smaller so players load less.

## Install

1. Download `TeamTonex-AIO-win64.zip` from [Releases](https://github.com/TeamTonex/TeamTonex-AIO/releases/latest).
2. Unzip it anywhere you can write to (not `Program Files`).
3. Run `TeamTonex AIO.exe`. Keep the `fmtool` folder next to it.

You need Windows 10 or 11 and your own copy of GTA V. The game is only read; nothing in it changes. The interface uses Microsoft Edge WebView2, which is already on most computers; if it's missing, the program opens the page to get it.

## Updates

The program keeps itself up to date from GitHub: it checks for a new version when it starts and every 30 minutes, and you can check yourself in **Settings > Check for updates**. Updates install by themselves and the program restarts. Your designs and settings are kept.

If this project is taken down, the program stops working. Being offline never stops it.

The only things the program connects to are GitHub, for updates, and the mod pages you open yourself. Nothing about you or your designs is sent anywhere.

## FAQ

**How do I make custom clothing for FiveM?**
Open the Clothing tab, pick a piece, paint it or add your own image, and press Export for FiveM. You get a resource with the clothing already named the way FiveM streams it. Put it in `resources`, add `ensure` to `server.cfg`, and it shows up in your clothing menu.

**How do I make an MLO interior for FiveM?**
Open the Interiors tab, start from a ready interior or draw your own rooms, add doors, furniture and lights, and pick where it stands on the map. Export for FiveM gives you a resource with the interior, its collision and its map files. A shell for housing scripts is made the same way.

**How do I convert a gta5-mods car to FiveM?**
In the Mods tab, paste the car's gta5-mods.com link and click Download on the page that opens, or pick the file you already downloaded. The program unpacks the archive and its `dlc.rpf`, and writes the `fxmanifest.lua`, `stream` folder, meta files and the car's name for you.

**How do I add sirens or an LED lightbar to a FiveM car?**
Open the car in the Vehicles tab, go to Lights, and either draw a line where the lights should go or pick a ready-made set. The program adds siren bones if the car has none and writes the `carcols.meta` siren setting.

**Is it heavy on the computer?**
No. Since 1.5 the program is written in Rust and takes about 90 MB on disk. The tabs use a few hundred MB of memory; the Sign tab needs the most, because it shows the real hill, and gives it back when you leave.

**Is it really free?**
Yes. There is no account, no watermark and nothing to pay.

**Does it work without GTA V?**
No. Models and textures come from your own copy of GTA V, which the program only reads.

## Good to know

- Mods and clothing packs belong to their authors. Check what each author allows before you share or sell the result.
- Clothing from this program has no collision, armour or damage data, so it can't be used to cheat.
- Single-player scripts (`.asi`, `.dll`) can't run on FiveM and are left out of converted mods.

## Help

- **Found a bug?** In the program, **Settings > Help > Report a bug** opens the form with your version filled in. Or [open an issue](https://github.com/TeamTonex/TeamTonex-AIO/issues/new/choose) here.
- **Have an idea?** **Settings > Help > Suggest an idea**, or the same link.
- **Question?** Ask in [Discussions](https://github.com/TeamTonex/TeamTonex-AIO/discussions).

## Licence

TeamTonex AIO is free to use, but it isn't open source: see [LICENSE](LICENSE). It is not affiliated with Rockstar Games, Take-Two Interactive or Cfx.re.
