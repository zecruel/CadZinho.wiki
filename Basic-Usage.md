# Interface overview

![overview](https://user-images.githubusercontent.com/17029180/231463870-29946eaf-266a-455c-bac2-7922796b963c.svg)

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

Attention: existing output files will be overwritten without warning.

![print1](https://user-images.githubusercontent.com/17029180/231467029-1b3d1795-59b0-4379-80cd-8bab35b05f0e.png)
![print2](https://user-images.githubusercontent.com/17029180/231467043-0a463ea4-f72a-4c9f-82e8-da8ca90593f1.png)
![print3](https://user-images.githubusercontent.com/17029180/231467045-da2cc7e5-91aa-4421-b95e-08f8c4db35ea.png)

### Export
Export current drawing to other file formats. It is possible to generate G-code and HPGL files, typical formats used by CNC engraving and cut machines. This is still a preview feature, a work in progress.

Attention: existing output files will be overwritten without warning.

![export1](https://user-images.githubusercontent.com/17029180/231467513-e8c36458-24d2-46f8-a5b3-1846fcecbe00.png)
![export2](https://user-images.githubusercontent.com/17029180/231467525-f3bbf4d7-12dc-49ce-a744-9ea345a073f4.png)

## Edit

![edit](https://user-images.githubusercontent.com/17029180/231530770-501a11c8-498e-48c1-92ed-0951a5c6fd48.svg)

### Copy
Copy selected elements in drawing. This tool does not occupy the system clipboard. Keyboard shortcut: **Ctrl+C**

### Cut
Copy and erase selected elements in drawing. This tool does not occupy the system clipboard. Keyboard shortcut: **Ctrl+X**

### Paste
Put copied elements in drawing. This tool does not use the system clipboard, serving only to paste drawing elements.
It enters an interactive mode, where it is possible to control some parameters, such as scale and angle. Keyboard shortcut: **Ctrl+V**

![paste](https://user-images.githubusercontent.com/17029180/231533261-a068d4af-7a2d-4828-b0c4-ec511e92c2ec.png)

### Undo
Undo changes. Not all operations can be undone by this tool, eg. layer creation. Keyboard shortcut: **Ctrl+Z**

### Redo
Redo the changes. Keyboard shortcut: **Ctrl+R**

## Managers

![managers](https://user-images.githubusercontent.com/17029180/231545419-4978d144-e0fb-458a-a185-bc686dd6e292.svg)

### Layers

See [Layer Management](https://github.com/zecruel/CadZinho/wiki/Intermediate-Usage#layer-management) at Intermediate Usage

### Text Styles

Text styles and fonts management

![tstyle1](https://user-images.githubusercontent.com/17029180/231546142-fa1bf7d6-035e-444d-9ebe-42f3181a9304.png)
![tstyle2](https://user-images.githubusercontent.com/17029180/231546151-d9aa0c38-c056-4261-8d4a-0504fcb9a5b1.png)
![tstyle3](https://user-images.githubusercontent.com/17029180/231546155-d0a0b740-a7c2-4d6d-9831-4c0c1a13ed06.png)
![tstyle4](https://user-images.githubusercontent.com/17029180/231546158-81d78de6-aae8-4b26-a37d-b53f7aaca8b4.png)
![tstyle5](https://user-images.githubusercontent.com/17029180/231546162-cee0d4e6-467d-4c31-802d-4a1bd7946d8a.png)

### Line Types

Line types management

![ltyp_mng1](https://user-images.githubusercontent.com/17029180/231546568-ff8018e0-9ffa-4492-9fba-60b7b5e0c26b.png)
![ltyp_mng2](https://user-images.githubusercontent.com/17029180/231546575-50b407e0-5184-4264-b294-95b85e1f642a.png)
![ltyp_mng3](https://user-images.githubusercontent.com/17029180/231546584-cc03f4b2-1620-4c48-87d4-de941ab9caef.png)
![ltyp_mng4](https://user-images.githubusercontent.com/17029180/231546587-c7446ecb-e293-4f93-b728-1eef42617646.png)

### Blocks

Blocks management

![blk_mng1](https://user-images.githubusercontent.com/17029180/231546939-70630b9b-4512-42ea-8110-98a75ccb275d.png)
![block_creation](https://user-images.githubusercontent.com/17029180/231546929-b603bf2f-eb0a-47a3-91bd-71b24b288023.png)

## View

![view](https://user-images.githubusercontent.com/17029180/231551802-df2ab0f8-3f5a-45f3-a61d-2715c9b1fc8a.svg)

### Zoom
Zoom modes: 
* Zoom in and out: the mouse wheel can be used as well
* Rectangle
* Adjust: fit all visible elements in current window size.

### Redraw
Force parse and redraw elements.

### Pan
Pan the view in desired direction. In addition, dynamic pan mode can be activated by the middle mouse button press.

## Miscellaneous

![misc](https://user-images.githubusercontent.com/17029180/231557370-597e13ad-286c-40be-b936-3a0a65b2465b.svg)

### Script
CadZinho programming skills, using the Lua language. See at [Advanced - Script](https://github.com/zecruel/CadZinho/wiki/Advanced-Usage#script).


### Config

CadZinho configuration.

![config1](https://user-images.githubusercontent.com/17029180/231559279-06d79a23-b71a-484c-9d99-3ff68552f958.png)
![config2](https://user-images.githubusercontent.com/17029180/231559288-a8f9d746-d8fb-4cd8-aed6-781e3a81bb9d.png)
![config3](https://user-images.githubusercontent.com/17029180/231559292-a6bcf16b-ce4f-4a2d-9531-c7bb5c1eab9c.png)

See more at [Advanced - Configuration](https://github.com/zecruel/CadZinho/wiki/Advanced-Usage#configuration).

Elements raw information:

![info](https://user-images.githubusercontent.com/17029180/231559797-6b73c01c-f040-4d66-9f97-386cc22be471.png)

See more at [Development - DXF Format](https://github.com/zecruel/CadZinho/wiki/Development#dxf-format).

3D view (test preview):

![3d](https://user-images.githubusercontent.com/17029180/231559935-b0b19bdb-e63d-465d-96a2-ede91d462c50.png)

### About

About CadZinho.

![about](https://user-images.githubusercontent.com/17029180/231560041-69a4bd59-1f9f-4d9d-b775-2a3db8a8184e.png)
