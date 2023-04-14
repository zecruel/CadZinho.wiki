# Drawing Area

# Main Tools
## File

![file](https://user-images.githubusercontent.com/17029180/231464458-c7a42c52-c8c7-4182-b4cf-d0866d65f6f0.svg)

### New
Create a new drawing : clear current buffer, load default drawing file (seed.dxf).

### Open
Open a existing drawing file (.dxf). You can type the file path (paste or drop is accepted), or choose one from the recent list, or use the file explorer (see the picture below).

![open](https://user-images.githubusercontent.com/17029180/231466645-7f5af445-06f6-42af-84a9-0b79632f6b5b.png)

### Save
Write current drawing buffer to file in DXF 2007 format. If the file exists, a warning will be displayed with confirmation to overwrite.

![overwrite](https://user-images.githubusercontent.com/17029180/231523660-4f81d8bb-0174-4b53-9a19-6eed46b68eb0.png)

### Print
Create a printable file from current drawing. It is possible to generate PDF, SVG, PS and image files.

**Attention**: existing output files will be overwritten without warning.

![print1](https://user-images.githubusercontent.com/17029180/231467029-1b3d1795-59b0-4379-80cd-8bab35b05f0e.png)
![print2](https://user-images.githubusercontent.com/17029180/231467043-0a463ea4-f72a-4c9f-82e8-da8ca90593f1.png)
![print3](https://user-images.githubusercontent.com/17029180/231467045-da2cc7e5-91aa-4421-b95e-08f8c4db35ea.png)

### Export
Export current drawing to other file formats. It is possible to generate G-code and HPGL files, typical formats used by CNC engraving and cut machines. This is still a preview feature, a work in progress.

**Attention**: existing output files will be overwritten without warning.

![export1](https://user-images.githubusercontent.com/17029180/231467513-e8c36458-24d2-46f8-a5b3-1846fcecbe00.png)
![export2](https://user-images.githubusercontent.com/17029180/231467525-f3bbf4d7-12dc-49ce-a744-9ea345a073f4.png)

## Edit

![edit](https://user-images.githubusercontent.com/17029180/231530770-501a11c8-498e-48c1-92ed-0951a5c6fd48.svg)

### Copy, Cut and Paste
These tools were designed to transfer elements between files or between application instances. For elements of the same drawing, it is more suitable to use the [modification tools](https://github.com/zecruel/CadZinho/wiki/Basic-Usage#modify).

These tools does not occupy the system clipboard, serving only to drawing elements.

Keyboard shortcuts: 
* Copy: **Ctrl+C**
* Cut: **Ctrl+X**
* Paste: **Ctrl+V**

### Undo and Redo
Undo / Redo changes. Not all operations can be undone by these tools, eg. layer creation. 

Keyboard shortcuts: 
* Undo: **Ctrl+Z**
* Redo: **Ctrl+R**

## Managers

![managers](https://user-images.githubusercontent.com/17029180/231545419-4978d144-e0fb-458a-a185-bc686dd6e292.svg)

### Layers

See [Layer Management](https://github.com/zecruel/CadZinho/wiki/Intermediate-Usage#layer-management) in Intermediate Usage section.

### Text Styles

See [Text Styles and fonts management](https://github.com/zecruel/CadZinho/wiki/Intermediate-Usage#text-styles-management) in Intermediate Usage section.

### Line Types

See [Line Types Management](https://github.com/zecruel/CadZinho/wiki/Intermediate-Usage#line-types-management) in Intermediate Usage section.

### Blocks

See [Blocks Management](https://github.com/zecruel/CadZinho/wiki/Intermediate-Usage#blocks-management) in Intermediate Usage section.

## View

![view](https://user-images.githubusercontent.com/17029180/231551802-df2ab0f8-3f5a-45f3-a61d-2715c9b1fc8a.svg)

### Zoom
Zoom modes: 
* Zoom in and out: the mouse wheel can be used as well
* Rectangle
* Adjust: fit all visible elements in current window size.

Keyboard shortcuts:
* Zoom in: **Ctrl+** ➕
* Zoom out: **Ctrl+** ➖

### Redraw
Force parse and redraw elements.

### Pan
Pan the view in desired direction. In addition, dynamic pan mode can be activated by the middle mouse button press.

Keyboard shortcuts:
* Pan up: **Ctrl+** ⬆️
* Pan down: **Ctrl+** ⬇️
* Pan left: **Ctrl+** ⬅️
* Pan right: **Ctrl+** ➡️

## Miscellaneous

![misc](https://user-images.githubusercontent.com/17029180/231557370-597e13ad-286c-40be-b936-3a0a65b2465b.svg)

### Script
CadZinho programming skills, using the Lua language. See at [Advanced - Script](https://github.com/zecruel/CadZinho/wiki/Advanced-Usage#script).

### Config

CadZinho configuration. See more in [Advanced - Configuration](https://github.com/zecruel/CadZinho/wiki/Advanced-Usage#configuration), in [Translations](https://github.com/zecruel/CadZinho/wiki/Translations), in [Development - DXF Format](https://github.com/zecruel/CadZinho/wiki/Development#dxf-format) and [3D View](https://github.com/zecruel/CadZinho/wiki/Development#3d).

![config1](https://user-images.githubusercontent.com/17029180/231559279-06d79a23-b71a-484c-9d99-3ff68552f958.png)

### About

About CadZinho.

![about](https://user-images.githubusercontent.com/17029180/231560041-69a4bd59-1f9f-4d9d-b775-2a3db8a8184e.png)

# Properties

### Layer
![layer1](https://user-images.githubusercontent.com/17029180/232130193-1213c581-4241-4573-9b22-4970380b0c38.png)

### Color
![color1](https://user-images.githubusercontent.com/17029180/232129976-5babec59-bc65-4704-9b1e-445474e02474.png)

### Line type
![ltype1](https://user-images.githubusercontent.com/17029180/232130164-15002216-6f04-4f35-81d9-1054a1bdc752.png)

### Line weight
![lw1](https://user-images.githubusercontent.com/17029180/232130148-83c91765-b8ad-4ff3-91c3-143af49e89c8.png)

# Quick Tools

![quick](https://user-images.githubusercontent.com/17029180/232125931-46126050-ffdb-446f-a1db-e10f283c5ca9.svg)

### Select


### Measure
### Element properties
### Find and Replace
### Plugins

See in [Advanced - Plugins](https://github.com/zecruel/CadZinho/wiki/Advanced-Usage#plugins).

# Drawing Tools
## Place

![place](https://user-images.githubusercontent.com/17029180/232125611-7fe434c4-1406-4a3b-9da6-825f48e3e5fd.svg)

### Line

### Polyline

### Rectangle

### Text

### Circle and Arc

### Ellipse

### Point

### Spline

### Hatch

### Rich Text

### Insert Block


## Modify

![modify](https://user-images.githubusercontent.com/17029180/232125750-75951a41-4a16-49bd-8ad4-9cc5e4d6211d.svg)

### Move

### Duplicate

### Scale

### Rotate

### Mirror

### Remove

### Explode

### Add Attribute

### Edit Attribute

### Edit Text

### Text Properties

### Vertex


## Dimmensions

See in [Intermediate - Dimmensions](https://github.com/zecruel/CadZinho/wiki/Intermediate-Usage#dimmensions).

# Coordinates

# Attractors

# Navigation
