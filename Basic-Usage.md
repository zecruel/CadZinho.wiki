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

### Copy
Copy and erase selected elements in drawing. This tool does not occupy the system clipboard. Keyboard shortcut: **Ctrl+X**

### Paste
Put copied elements in drawing. This tool does not use the system clipboard, serving only to paste drawing elements.
It enters an interactive mode, where it is possible to control some parameters, such as scale and angle. Keyboard shortcut: **Ctrl+V**
![paste](https://user-images.githubusercontent.com/17029180/231533261-a068d4af-7a2d-4828-b0c4-ec511e92c2ec.png)

### Undo
Undo changes. Not all operations can be undone by this tool, eg. layer creation. Keyboard shortcut: **Ctrl+Z**

### Redo
Redo the changes. Keyboard shortcut: **Ctrl+Z**
