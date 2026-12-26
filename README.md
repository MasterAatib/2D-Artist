# 2D Artist

A pixel art and texture editor for Minecraft Bedrock add-ons and other game art. Layers, editable text, a selection you paint, tiling preview and a gallery of all your drawings. It runs in your browser, works offline after the first visit, and never uploads your pictures.

**[Open the editor](https://masteraatib.github.io/2D-Artist/tool.html)** (mouse, keyboard or pen tablet) · **[Touch version](https://masteraatib.github.io/2D-Artist/touch.html)** (phones and tablets) · **[Download for Windows](https://github.com/MasterAatib/2D-Artist/releases/latest/download/2D-Artist-win64.zip)** · **[Home page](https://masteraatib.github.io/2D-Artist/)**

![The 2D Artist editor with a 32 by 32 stone texture, the 3 by 3 tiling preview open, and a layer list](assets/shot-editor.png)

## Features

**Drawing**

- Eleven brushes: pencil, pen, marker, soft brush, airbrush, spray, chalk, ink, calligraphy, dotted and stamp. Import a PNG as your own stamp shape.
- Eraser, smudge, bucket fill, gradient, eyedropper, line, rectangle and ellipse.
- A stabilizer for smooth lines and mirror drawing.
- Shift+click draws a straight line from your last point.

**Layers and text**

- Up to 24 layers with opacity, blend modes, alpha lock and layer lock.
- Every piece of text gets its own layer, stays editable, and can be dragged into place.
- Import `.ttf`, `.otf`, `.woff` or `.woff2` fonts and they are there next time.
- Paste, import or drop in a picture and place it before it becomes a layer: move, resize, rotate, flip or tilt it in perspective, or press Fit, Fill or Stretch to match the canvas. A tick confirms it. This is in the editor for computers.

**A selection you paint**

- The Selection layer sits at the top of the layer list. Paint on it with any brush to mark an area, and erase to take parts away.
- Brushes, fills, moves, copy and colour changes then only touch what you painted.
- Invert the selection, grow it, shrink it, or soften its edge.

![A stone texture with three areas painted pink on the Selection layer](assets/shot-selection.png)

**Colour and filters**

- Adjust exposure, brightness, contrast, gamma, saturation, hue, temperature, tint and colour balance, or turn a layer grayscale or invert it.
- Blur, Gaussian blur, sharpen, pixelate, mosaic, noise, emboss, edge detection, outline, posterize and vignette.
- Every adjustment and filter shows a preview of the whole image next to the sliders. Press and hold the preview to see the original.
- Minecraft-inspired palettes: Wool, Wood, Stone, Nether and Nature.

![The Color adjustments window with sliders and a preview of the whole image](assets/shot-preview.png)

**Minecraft textures**

- Canvas sizes from 16×16 up to 4096 pixels a side.
- Pixel grid, and a 2×2, 3×3 or 5×5 tiling preview so you can see seams while you paint.
- Mirror painting (left–right, up–down or both).
- A UV template overlay that sits above your art without touching it.
- A texture checker, and highlighting for semi-transparent pixels.
- Animation frames, sprite sheet slicing and atlas building.

**Gallery**

- The editor opens on a gallery of all your drawings, like ibis Paint.
- Every drawing is saved automatically while you work and stays until you delete it yourself.
- Rename, duplicate or save a copy to a file from each drawing's ⋯ menu.

![The gallery with six pixel textures](assets/shot-gallery.png)

**Files**

- Open and save PNG, JPG, WebP, SVG, BMP and TGA.
- Export at 2× up to 16× with sharp pixels.
- The project format keeps your layers and editable text.
- Transparency is kept wherever the format allows it. Undo and redo cover everything.

**Touch version**

- A separate screen for phones and tablets, laid out like the painting apps you already know.
- One finger draws and taps. Two fingers move, zoom and rotate the canvas.
- Brush size and opacity are sliders at the edge of the screen.
- It uses the same gallery and files as the editor on the same device and browser.

<table>
  <tr>
    <td><img src="assets/touch-draw.png" alt="The touch version: drawing screen with size and opacity sliders and a bottom bar" width="220"></td>
    <td><img src="assets/touch-color.png" alt="The Color sheet with palette tabs" width="220"></td>
    <td><img src="assets/touch-layers.png" alt="The Layers sheet" width="220"></td>
  </tr>
</table>

## How to use it

### Draw your first picture

For a computer with a mouse, pen or trackpad. [Open the editor](https://masteraatib.github.io/2D-Artist/tool.html).

1. **Start a canvas.** The editor opens on your gallery. Press **+ New canvas**, pick a size such as 32×32 or type your own, give it a name, choose **White paper** or **Transparent**, and press **Create**.
2. **Pick a tool.** The tool bar is on the left: brush, eraser, smudge, bucket fill, gradient, eyedropper, line, rectangle, ellipse, text, select, move and pan. Hover over a tool to see its key.
3. **Choose a colour.** Drag in the colour square, type a hex code, or click a swatch. The palette buttons above the swatches (Basic, Wool, Wood, Stone, Nether, Nature) change which swatches you see.
4. **Draw.** Click and drag on the canvas. The options under the colours set the brush type, size and opacity. Scroll to zoom, hold <kbd>Space</kbd> and drag to pan. Hold <kbd>Shift</kbd> and click to draw a straight line from where you stopped. <kbd>Alt</kbd>+click picks a colour from the picture.
5. **Put details on layers.** Press **+ Add** in the Layers panel and draw on the new layer. The ● beside a layer hides it, the arrow buttons reorder it, and Opacity and Blend mix it with the layers below. The text tool puts every piece of text on its own layer. Click the text again to edit it.
6. **Fix mistakes.** <kbd>Ctrl</kbd>+<kbd>Z</kbd> undoes and <kbd>Ctrl</kbd>+<kbd>Y</kbd> redoes. Undo covers drawing, layers, text and colour changes.
7. **Keep it.** The drawing is already saved in your gallery. For a file, press <kbd>Ctrl</kbd>+<kbd>S</kbd> and choose the project type to keep your layers, or press <kbd>Ctrl</kbd>+<kbd>E</kbd> to export a PNG, JPG, WebP, SVG, BMP or TGA, enlarged up to 16× with sharp pixels.

### Make a Minecraft texture

For block, item and entity textures in a Bedrock add-on or resource pack.

1. **Start at the right size.** Press **+ New canvas** and choose 16×16, 32×32, 64×64, 128×128 or 256×256 to match your pack. Choose **Transparent** if the texture needs see-through parts.
2. **Turn on the helpers.** Open the **Minecraft** menu. **Pixel grid** shows every pixel. **Tiling preview** repeats your texture 2×2, 3×3 or 5×5 beside the canvas. **Mirror painting** paints left–right, up–down or both at once.
3. **Paint with a Minecraft palette.** In the colour panel choose Wool, Wood, Stone, Nether or Nature. Pick the **Pixel pencil** brush to place single, sharp pixels. Its cursor is a square that matches the pixel you will paint.
4. **Check it.** **Minecraft › Texture checker** tells you whether the sides are powers of two and multiples of 16, and whether any pixels are semi-transparent. **Highlight semi-transparent pixels** shows you where they are.
5. **Use the extras when you need them.** **Import UV template** and **UV template overlay** put a model's UV map over your art without painting on it. **Animation frames** works on a tall image of stacked frames: set the frame height and press Play. **Sprite sheet and atlas** slices a sheet into pieces or builds an atlas.
6. **Export.** Press <kbd>Ctrl</kbd>+<kbd>E</kbd>, choose PNG and 1× for the pack. Pick 8× or 16× for a big preview picture with sharp pixels.

### Place a picture on your drawing

In the editor for computers. The touch version still places a picture straight away. [Open the editor](https://masteraatib.github.io/2D-Artist/tool.html).

1. **Bring the picture in.** Copy an image from a web page, a screenshot or another program and press <kbd>Ctrl</kbd>+<kbd>V</kbd>. You can also press **Paste** in the Layers panel, choose **File › Import image as layer…**, or drop an image file onto the canvas. Something you copied inside the editor with <kbd>Ctrl</kbd>+<kbd>C</kbd> opens the same way. If you drop several files, they wait in line and each one opens after you place or cancel the one before.
2. **Look at it on the canvas.** The picture appears with a blue frame, and a **Place image** panel opens below the canvas. Nothing is added to your drawing yet. Drag the panel by its title to move it, or press **Hide options** to make it smaller.
3. **Move, resize and turn it.** Drag the picture to move it. Drag a corner to resize it and keep its shape, or hold <kbd>Shift</kbd> to stretch it freely. Drag a square on an edge to stretch just that side, and hold <kbd>Alt</kbd> to resize from the middle. The round dot above the picture turns it, and <kbd>Shift</kbd> snaps the turn to 15° steps. The arrow keys nudge it 1 pixel, or 10 with <kbd>Shift</kbd>. For exact values, type into X, Y, Width, Height, Scale or Rotate in the panel. **Flip** mirrors it.
4. **Fit it to the canvas.** **Fit to canvas** shows the whole picture as large as it will go. **Fill canvas** covers the canvas and crops what sticks out. **Stretch** matches both sides exactly, so the shape changes. **Original size** uses one picture pixel for each canvas pixel. **Center** moves it to the middle. The first four also undo any turn or tilt.
5. **Tilt it.** Open the **Perspective** tab and drag a corner to tilt or skew the picture. A dot on an edge slides that whole edge. **Reset perspective** makes it a plain rectangle again, and moving, resizing and turning still work on the tilted picture.
6. **Choose smooth or sharp.** **Smooth** blends pixels, which suits photos and shrunk pictures. Switch it off to keep hard pixel edges for pixel art and textures. It turns on by itself when a picture is shrunk, and you can change it at any time.
7. **Confirm.** Press **✓ Place** or <kbd>Enter</kbd>. The picture becomes one new layer just above the layer you were on, and the part outside the canvas is cropped. One <kbd>Ctrl</kbd>+<kbd>Z</kbd> removes it again. Press **✕ Cancel** or <kbd>Esc</kbd> to throw the picture away. While you place a picture, <kbd>Ctrl</kbd>+<kbd>Z</kbd> and <kbd>Ctrl</kbd>+<kbd>Y</kbd> step through your changes in the panel, and the tools, menus and layers wait.

### Keyboard shortcuts

On a Mac, use <kbd>Cmd</kbd> where it says <kbd>Ctrl</kbd>. Press <kbd>Ctrl</kbd>+<kbd>K</kbd> to search every tool and command by name.

| Tools | Key | | Edit and files | Keys |
| --- | --- | --- | --- | --- |
| Brush | <kbd>B</kbd> | | Undo, Redo | <kbd>Ctrl</kbd>+<kbd>Z</kbd>, <kbd>Ctrl</kbd>+<kbd>Y</kbd> |
| Eraser | <kbd>E</kbd> | | Open | <kbd>Ctrl</kbd>+<kbd>O</kbd> |
| Smudge | <kbd>S</kbd> | | Save, Save As | <kbd>Ctrl</kbd>+<kbd>S</kbd>, <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>S</kbd> |
| Fill | <kbd>G</kbd> | | Export image | <kbd>Ctrl</kbd>+<kbd>E</kbd> |
| Gradient | <kbd>D</kbd> | | Select all, Deselect | <kbd>Ctrl</kbd>+<kbd>A</kbd>, <kbd>Esc</kbd> |
| Eyedropper | <kbd>I</kbd> | | Invert selection | <kbd>Ctrl</kbd>+<kbd>I</kbd> |
| Line | <kbd>L</kbd> | | Duplicate layer | <kbd>Ctrl</kbd>+<kbd>D</kbd> |
| Rectangle | <kbd>R</kbd> | | Copy, Cut, Paste | <kbd>Ctrl</kbd>+<kbd>C</kbd>, <kbd>Ctrl</kbd>+<kbd>X</kbd>, <kbd>Ctrl</kbd>+<kbd>V</kbd> |
| Ellipse | <kbd>O</kbd> | | Clear the selection | <kbd>Del</kbd> |
| Text | <kbd>T</kbd> | | Place text | <kbd>Ctrl</kbd>+<kbd>Enter</kbd> |
| Select | <kbd>M</kbd> | | | |
| Move | <kbd>V</kbd> | | | |
| Pan | <kbd>H</kbd> | | | |

| View and drawing | Keys |
| --- | --- |
| Zoom at the pointer | Scroll wheel |
| Rotate the view | <kbd>Alt</kbd> + scroll |
| Pan | <kbd>Space</kbd> + drag |
| Fit to screen, zoom to 100% | <kbd>Ctrl</kbd>+<kbd>0</kbd>, <kbd>Ctrl</kbd>+<kbd>1</kbd> |
| Zoom in, zoom out | <kbd>+</kbd>, <kbd>-</kbd> |
| Smaller, bigger brush | <kbd>[</kbd>, <kbd>]</kbd> |
| Straight line from the last point | <kbd>Shift</kbd> + click |
| Pick a colour (brush and smudge) | <kbd>Alt</kbd> + click |

### Draw with your fingers

For a phone or tablet, with or without a pen. [Open the touch version](https://masteraatib.github.io/2D-Artist/touch.html).

1. **Start a canvas.** In the gallery, tap **+ New canvas**, choose a size and tap **Create**. A short guide to the gestures shows the first time.
2. **Draw with one finger.** One finger does what a click does: draw, fill, pick a colour, select, move. The two sliders on the edge of the screen set brush size and opacity. Drag one and a circle previews the brush.
3. **Move the canvas with two fingers.** Drag to pan, pinch to zoom and twist to rotate. The zoom number in the corner fits the drawing to the screen when you tap it.
4. **Use the bottom bar.** Tap **Brush** to switch between brush and eraser. **Tools**, **Options**, **Color** and **Layers** open sheets from the bottom. **Undo** and **Redo** repeat while you hold them. **Menu** holds every command.
5. **Get more room.** Open **Menu**, then **Hide tools** for a clean canvas. The arrow at the top left returns to the gallery. Your drawing is saved automatically.

| Gesture | What it does |
| --- | --- |
| 1 finger | Draw, tap, drag. It does what a mouse click does. |
| 2 fingers, drag | Move the canvas around. |
| 2 fingers, pinch | Zoom in and out. |
| 2 fingers, twist | Rotate the canvas. It clicks into upright when you get close. |
| Tap with 2 fingers | Undo. |
| Tap with 3 fingers | Redo. |
| Add a finger while drawing | The stroke is cancelled, so a pinch never leaves a mark. |

With a pen, the pen draws and your fingers keep moving the canvas. Fingers are ignored while the pen touches the screen.

## Download and install, step by step

There are three ways to use 2D Artist. It is the same editor and the same files in all three.

### Windows app

Needs Windows 10 or 11 (64-bit). About 145 MB. No installer and no administrator rights. On a Mac or Linux computer, use the browser or install it as an app instead.

1. **Download the zip.** [Download `2D-Artist-win64.zip`](https://github.com/MasterAatib/2D-Artist/releases/latest/download/2D-Artist-win64.zip), or open the [Releases page](https://github.com/MasterAatib/2D-Artist/releases/latest) and download it under **Assets**. It is saved in your Downloads folder. If your browser asks whether to keep the file, choose **Keep**.
2. **Extract it.** Open your Downloads folder, right-click `2D-Artist-win64.zip` and choose **Extract All…**. Pick a place you will remember, such as Documents or your Desktop, then press **Extract**. Do not run the program from inside the zip window. It needs the other files in the folder beside it.
3. **Open the folder.** Open the new folder until you see `2D Artist.exe`. Keep everything in that folder together. You can move the whole folder later.
4. **Start it.** Double-click `2D Artist.exe`. The first start takes a few seconds, then your gallery opens.
5. **If Windows shows a blue box,** it says "Windows protected your PC" because the program is not code-signed. Press **More info**, then **Run anyway**. Windows normally asks only the first time.
6. **Make a shortcut (optional).** Right-click `2D Artist.exe`, choose **Send to**, then **Desktop (create shortcut)**. On Windows 11, choose **Show more options** first.
7. **Draw.** Press **+ New canvas** in the gallery. The app uses the normal Windows Open and Save windows.

Your drawings are kept in `%APPDATA%\2D Artist\projects`. Paste that into the address bar of File Explorer to open the folder. They are stored outside the program folder, so they carry over to a newer version.

**To update,** download the newest zip and extract it to a new folder. **To remove the app,** delete its folder. Delete `%APPDATA%\2D Artist` as well if you want your drawings and settings gone too.

### Install it as an app

Gets its own window and icon, opens with no internet after the first visit, and updates itself when you are online. Menu names differ a little between browser versions.

**Chrome or Edge on Windows, Mac, Linux or Chromebook**

1. Open [the editor](https://masteraatib.github.io/2D-Artist/tool.html).
2. Click the install icon at the right end of the address bar. It looks like a small screen with a down arrow. You can also use **File › Install as an app…** in the editor.
3. Press **Install**.
4. It opens in its own window. Find it in the Start menu, Launchpad or your app list, and pin it to the taskbar or dock if you like.

**Android phone or tablet (Chrome)**

1. Open the [touch version](https://masteraatib.github.io/2D-Artist/touch.html) in Chrome.
2. Tap the three dots at the top right.
3. Tap **Install app**. If you only see **Add to Home screen**, tap that instead.
4. Tap **Install**. The app appears on your home screen and in your app list, and opens full screen.

**iPhone or iPad (Safari)**

1. Open the [touch version](https://masteraatib.github.io/2D-Artist/touch.html) in Safari.
2. Tap the **Share** button, the square with an arrow pointing up.
3. Choose **Add to Home Screen**. You may need to scroll down the list to find it.
4. Tap **Add**. The icon appears on your Home Screen and opens full screen.

**Safari 17 or newer on a Mac**

1. Open [the editor](https://masteraatib.github.io/2D-Artist/tool.html) in Safari.
2. Choose **File › Add to Dock…** in the menu bar.
3. Press **Add**. The app appears in your Dock and in Launchpad.

Firefox on a computer does not offer an install button for this. Use it in the browser, or use the Windows app.

### Use it in your browser

No download and no account. Works in current Chrome, Edge, Firefox and Safari.

1. **Open the page.** Open [the editor](https://masteraatib.github.io/2D-Artist/tool.html) on a computer, or the [touch version](https://masteraatib.github.io/2D-Artist/touch.html) on a phone or tablet.
2. **Make a canvas.** In the gallery press **+ New canvas**, then start drawing. Your work saves in this browser as you go.
3. **Bookmark it.** Use the star in your browser's address bar, or add a bookmark from the browser menu on a phone. After one visit while online, it also opens with no internet.
4. **Keep a backup of anything important.** In the gallery, open the ⋯ menu on a drawing and choose **Save a copy to a file**. Browsers can clear their storage, and a file copy is safe from that.

## Questions

**Does it work offline?** Yes, once you have opened it while online. After that the editor loads from a copy saved in your browser, whether you open it from the site or as an installed app. When you are back online, the next visit picks up any newer version.

**Are my pictures uploaded anywhere?** No. Everything happens on your device. Your gallery lives in your browser's storage on that device. Drawings stay there until you delete them, but clearing the site's data in the browser settings erases them too, so use **Save a copy to a file** on a drawing you cannot lose. The Windows app keeps your drawings as files in `%APPDATA%\2D Artist\projects`.

**How do I move a drawing between my phone and my computer?** In the gallery, open the ⋯ menu on the drawing and choose **Save a copy to a file**. That file keeps your layers. Send it to the other device by cloud drive, USB cable or a message to yourself. There, open the gallery, press **Open file…** and pick it. The editor and the touch version read the same files.

**Where do saved files go?** Save and Save As write to a file you choose. Chrome and Edge show a normal save window and keep saving into the same file. Firefox and Safari download the file to your Downloads folder instead. The Windows app always uses the Windows save window.

**How do I update it?** In the browser and as an installed app, there is nothing to do. Open it while you are online and the next visit uses the newest version. For the Windows app, download the newest zip and extract it to a new folder. Your drawings carry over.

**Is the SVG a vector drawing?** No. The SVG holds your picture as an embedded image. It opens in any SVG viewer, but you cannot edit shapes in it. Use the project format when you want to keep editing with layers.

**Found a bug or want a feature?** [Open an issue](https://github.com/MasterAatib/2D-Artist/issues) and describe what happened or what you need.

## Credits

Minecraft is a trademark of Mojang AB. 2D Artist is an independent tool and is not affiliated with or endorsed by Mojang or Microsoft.

The headline font, Pixelify Sans, is used under the SIL Open Font License 1.1.
