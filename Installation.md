
## You can download the latest version of CadZinho from GitHub releases page at [https://github.com/zecruel/CadZinho/releases/latest](https://github.com/zecruel/CadZinho/releases/latest)

## NOTE: It's recommended that you install the latest drivers for your video card since CadZinho uses OpenGL to take advantage of hardware acceleration for rendering.

# Windows
Download the latest windows.zip (or windows_msvc.zip) to your computer, unzip it to a folder of your choice, authorize the execution of cadzinho.exe and run it. No administrator privileges required.

# Linux
There are some ways to install CadZinho on Linux:

### Regular way

Download the latest linux.zip, unzip it to:
* ~/.local/    -   for current user only, or
* /usr/     - for all users (need root privileges)

Make cadzinho file executable (chmod +x) and run it.

### AppImage

Download the latest linux_appimage.zip, unzip it to a folder of your choice, make CadZinho-x86_64.AppImage file executable (chmod +x) and run it.

### macOS

Download the latest macos.zip to your computer, double click on the icon to open the archive, copy CadZinho.App to your Applications folder and then launch it from there.

# Compile from source

### Dependencies
Headers and libraries not included in source code:

* C standard library
* SDL 2.0 - [https://www.libsdl.org/index.php](https://www.libsdl.org/index.php)
* Lua 5.4 - [https://www.lua.org/](https://www.lua.org/)
* OpenGL 3.2 - [https://www.opengl.org/](https://www.opengl.org/)
* GLEW 2.1.0 - [http://glew.sourceforge.net/](http://glew.sourceforge.net/)
* dirent - [https://github.com/tronkko/dirent](https://github.com/tronkko/dirent)