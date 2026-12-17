# Changelog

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
