Creates tiles of your map on different zoom levels and saves them into single files. A webpage ("index.html") is constructed next to the exported files for easy viewing of your interactive map.

## Export Settings Window

![](https://i.imgur.com/HIZJMwE.png)

### Export Folder
The directory where all exported files will be saved in.
The content of the folder will then look like this:
- file: "index.html"
- folder: "tiles" with subfolders "0", "1", ... for all zoom levels

### Options

**Output**

- [Tiles + HTML] Exports your sliced up map and the "index.html". Open this file with your web browser
- [Only Tiles] Exports only your sliced up map
- [Only HTML] Saves only the "index.html". Open this file with your web browser

**Min/Max Zoom Level**

- Which zoom levels to export. **Beware!** Zoom levels > 7 will take a significant time to export!

**Overwrite existing tile files**

- [Enabled] Tile files that already exist in the output folder will be **overwritten** by this export
- [Disabled] Tile files that already exist in the output folder will be **skipped** by this export

**Export as PNG instead of JPG**

- [Enabled] Tile files will be saved with PNG compression (transparency, but slower image load time due to bigger file size)
- [Disabled] Tile files will be saved with JPG compression (faster image load due to smaller file size, but no transparency)

**Cancel**

- Closes this window without saving any changes made in the settings

**Save + Cancel**

- Closes this window and changes made in the settings will be saved

**Export**

- Starts the export process based on your settings

## Export Status Window
Shows the current status of the export process.

![](https://i.imgur.com/dNyWraj.png)

### Abort
Stops the export process. Cannot be resumed afterwards!
