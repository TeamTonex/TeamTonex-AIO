# Changelog

## 1.7.0

Ready vests, bags and masks you can change, ready sets for services, gangs and mafia, and your own lettering and logo on them. Bags and Vests are now part of the Clothing tab.

### One Clothing tab

- Bags and Vests moved into Clothing, next to tops, pants, shoes, masks and accessories. A bag, a vest and a mask can be made together, seen together on the body and exported as one resource.
- Designs you saved in the old Bags and Vests tabs are still in My designs and open in Clothing.

### Ready types

- 21 new models of our own, each for the male and the female freemode body.
- Vests: police patrol, plate carrier, heavy tactical, paramedic, security, press and biker.
- Bags: school backpack, military rucksack, hiking pack, sports bag, sling bag and waist bag.
- Masks: balaclava, three-hole balaclava, bandana over the face, bandana round the neck, tube scarf, tube scarf with a skull, half mask and medical mask.
- Pick one under Create, change its colours, and switch parts such as pouches or the radio on and off. After that it is a piece like any other: paint it, resize it, sculpt it or cut it.

### Lettering and logos

- Write POLICE, SHERIFF, EMS, a name or anything else on the places made for it: chest, name tag and back. Pick the font and the colour.
- Put your own logo on any of those places. It is sized to fit, and stays a layer you can move and change.

### Ready sets

- One click dresses the body. Services: police patrol, police tactical unit, sheriff, ambulance crew, security guard, press and soldier. Gangs: street crews in seven colours and a biker club. Mafia: enforcer, cartel gunman, heist crew and back-room doctor.
- Save what you made as a set of your own, under Mine, and wear it again in any design.

### Worn together

- A vest goes on over the top worn with it, so a jacket or a hoodie no longer shows through. A bag goes on over the vest. Both can be turned off.
- Hair can be hidden under a mask: it is put away while the mask is on and comes back when it is taken off. This is on for balaclavas and off for the rest, and you can change it. The export adds a small script for it.

### Export

- The check after an export now also makes sure that the resource only adds its own pieces and doesn't replace or repeat clothing that is already in the game.
- A resource can't be given the name of one of the game's own clothing collections.

### Fixed

- A picture saved with a see-through background still had the floor and the shadow in it.

The ready types are new in this version. If something looks wrong in game, tell us from Settings > Help.

## 1.6.0

A new tab: Interiors. Draw the rooms, furnish them with the game's own props, and export a walk-in interior (MLO) or a shell for your housing script.

### Interiors

- Two kinds of export. A walk-in interior stands at a place on the map, with rooms, the doorways the game looks through, collision and lights. A shell is one model with its collision and a list of where its doors are, for housing scripts.
- Draw on a plan and see it in 3D beside it. Walk through the rooms before you export.
- Start from a ready interior: studio flat, apartment, motel room, office, police station, clinic, gym, shop, bar, garage or warehouse. Each one is an ordinary design you can change, or add to a design you already have.

### Rooms

- Room shapes: rectangle, L, T, U, cut corners, a bay and round. Drag corners and walls, and double-click a wall for a new corner.
- Floors above and a basement below, with stairs between them: straight, L or U, with their pitch, width, landing and handrails.
- Ceilings that are flat, slanting or with two slopes from a ridge. Columns, square or round, and low walls.
- Copy, paste and duplicate rooms with Ctrl+C, Ctrl+V and Ctrl+D, turned or mirrored, also from one design into another. Copy a whole level or repeat it above.

### Doors and windows

- Doors, open passages, windows and garage doors in any wall.
- Doors that open: pick one of the game's own doors from a list with pictures, best fit first. It can be pushed open, open by itself (garage doors), or be locked and unlocked with E.
- A lock can be kept to certain jobs, read from ESX or QBCore, and stays the same for every player on the server.

### Surfaces and furniture

- 21 surfaces for floors, walls and ceilings, in any colour: wood, parquet, tiles, mosaic, terrazzo, marble, carpet, brick, concrete and more. Each wall can have its own.
- Your own surfaces: make a tile pattern from a few choices, or bring a picture.
- Furnish with the game's own props, shown with pictures, with search, recent and starred ones. Their models stay in the game and are not copied.
- 17 furniture sets, such as a kitchen, a bedroom or an office desk, placed against a wall in one click. Save your own sets too.

### Light

- Ceiling lamps with their colour, brightness and reach.
- Eight ready looks for a room, from Warm home and Office white to Dim bar and Club colours. One click hangs the lamps and sets how bright the walls are.
- Lamps can burn always, only at night or only by day, and daylight can come in through the windows.
- Plain, Day and Night over the 3D view show how it will look.

### In the game's world

- The 3D view shows the real map around the place, read from your own game. Fly through it and click a building to put the front door in its wall.
- The export opens that building's wall and collision for your doorways and clears the rooms behind them. The changed copies of the game's files are made on your computer from your own game.
- A hidden way in: the building keeps its look and only stops being solid there.
- The building's outline is drawn on the plan with its lengths, and Fill the building makes the room as big as it allows.

### Export

- The resource comes with everything it needs: fxmanifest.lua, the map and type files, collision, textures, interiorproxies.meta, the door scripts, a README and a test command that takes you to the front door.
- The game's own collision is cleared out of your rooms, so nobody bumps into something they can't see. If something can't be moved, the export names it.
- Textures are kept small: packed, with smaller copies for distance, and the export says how much of the game's memory they take.
- After every export the program reads the files back and checks that they fit together: the manifest, the scripts, the models, the collision, the rooms and doorways, and the textures. This check now runs in the other tabs too.

Interiors is new in this version. If something looks wrong in game, tell us from Settings > Help.

## 1.5.0

The program is rewritten in Rust, every tab has a tidier look, and the clothing and vehicle editors got a lot of new tools.

### Rewritten in Rust

- Less memory. On our test computer the Sign tab now needs under 1 GB. It used to take about 1.5 GB, and around 5 GB after reading the hill for the first time. Most of it is given back after you leave the tab.
- About 90 MB on disk instead of almost 400, and a smaller download.
- The interface now runs on the WebView2 that comes with Windows. If your computer doesn't have it, the program opens Microsoft's download page for it.
- The helper that writes game files starts only when it's needed and closes again after 20 seconds.

### Look and layout

- The same colours with a cleaner look: tools are sorted into groups, and it is easier to see what is selected.
- Everything fits in a small window.
- Search in My designs.

### Clothing, bags and vests

- Fabrics that look like the real thing: cotton, denim, leather, corduroy, fleece, knit, flannel, ripstop, canvas, satin, puffer and tactical nylon.
- Wear: worn edges, stains, mud from below, washed-out colour, and shadow in the folds.
- New patterns, among them argyle, tie-dye, zebra, galaxy, multi-terrain and snow camo.
- A sewing brush that draws a stitched seam along the model.
- A colour mixer, and a picker that takes a colour from anywhere on the screen.
- Gradients with a middle colour, text with an outline and letter spacing, and picture controls for brightness, contrast and colour.
- Put a layer on the whole piece, only the sleeves, everything but the sleeves, one half, or just the parts you click.
- See the piece in a studio, a white room, sunshine, sunset or at night, on a body, on a dummy or on its own.
- Save a large picture of the piece, also with a see-through background for a shop page.

### Vehicles

- Tools are in four groups: Look, Body, Lights and Add.
- Emergency lights are simpler: pick colours and a flash, then a ready set, or draw a line on the car and pick what goes there.
- A livery over the whole car now exports on every car, also on cars that share one texture between parts. You choose if it shows on the sides, the roof and bonnet, or the front and back.
- The colour you pick is the colour the car spawns with. On cars without a carvariations.meta it used to get lost.
- Exports are about three times faster.

### Fixed

- Big cars that stopped with "no room left" now export.
- Your own fonts load again.
- A mod downloaded through the program is deleted once it's converted, so it doesn't fill your disk.

### Updating

- Version 1.1.3 updates by itself the next time you start it. Older versions show an Update button.
- Your designs, vehicle projects, saved parts and settings stay. The old program's files are cleaned up for you.

## 1.1.3

- Updates are now required. Every time the program starts it checks for a new version and, if there is one, downloads and installs it by itself before opening.
- If a new version comes out while the program is open, you get two minutes to save, then it updates. Designs save themselves.
- Without internet, or when GitHub can't be reached, the program opens as usual.

## 1.1.2

- Vehicles: open a car the way it was downloaded, as a .7z, .rar or .zip with folders and readmes. The program unpacks it and picks the car, the Add-On dlc.rpf first, otherwise the .yft and .ytd files.
- Mods: .7z downloads now open (7-Zip is included).
- Mods: when a car comes as both an Add-On and a Replace version, only the Add-On is used, so the resource no longer swaps out one of the game's own cars as well.

## 1.1.1

- Updates install quietly in the background and the program starts again on its own, with no window left waiting. This takes effect from the next update after this one.
- Sliders in every tab drag smoothly: grabbing the handle no longer makes it jump, the grab area is bigger, and Shift moves it in finer steps.
- Sign: the preview follows a slider while you drag it, not only after you let go.

## 1.1.0

- Sign: the real Vinewood hill from your own game, with its ground textures, roads, trees and the radio tower, instead of a drawn hill. It is read once, in about half a minute, the first time the Sign tab opens.
- Sign: the frame posts now reach the real ground, in the preview and in the exported sign.
- Sign: a softer sky with haze in the distance, and moonlight at night.
- Clothing: arms show in full under short and slanted sleeves, with no gaps at the hem.
- Bags and clothing: a note when all your imported pieces for a slot are made for the other body.
- Your imported packs and designs are found again when the program starts without its settings.

## 1.0.0

First public release.

- Bags, Clothing, Vests, Sign and Vehicles studios.
- Emergency lights: draw a line on the car to get light sets made for it, LED strips that follow the body, ready-made sets, and siren bones added to cars without them.
- Mods tab: any gta5-mods.com mod or downloaded file turned into a FiveM resource, with smaller textures.
- Updates from GitHub with one-click install, checked every 30 minutes or from Settings.
