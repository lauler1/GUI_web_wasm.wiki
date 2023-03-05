Welcome to the GUI_web_wasm wiki!

# GUI_web_wasm

This project is intended to study the viability of creating a minimal port of GTK to run inside WASM environment (Browser, or such as may be Wasmtime or Wasmer).

There are two main possibilities to study, see the picture
<img width="2127" alt="Drawing3" src="https://user-images.githubusercontent.com/93792331/201391012-434835b8-b68e-4f5e-92a3-223dc7f6cbb1.png">

I think the Browser approach seems to be an easier starting point.

## Running on a web browser

<img width="2159" alt="Drawing3 (1)" src="https://user-images.githubusercontent.com/93792331/201412462-78a0f69c-749e-4cdc-a323-947b25e37090.png">


## Examples of how to use Broadway GTK:

 - [broadway-runs-gtk-browser-apps](https://blog.desdelinux.net/en/broadway-runs-gtk-browser-apps/)
 - [gtk4 broadway](https://docs.gtk.org/gtk4/broadway.html)

## GTK Themes

 - [OSX Arc Shadow](https://github.com/thiagolucio/OSX-Arc-Shadow)
 - [stilo-themes](https://github.com/lassekongo83/stilo-themes)

# TODO List

- [X] Learn C/C++ compilation with WASM (emscripten)
- [X] Learn Dynamic Link with WASM and makefiles
- [X] Learn GTK code and compilation (GTK4???)
- [ ] Learn WASM Threads and Shared Memory
- [ ] Learn Broadway GTK to render windows in a web browser
- [ ] Learn how to make a minimal port of GTK
- [ ] Create a MVC GTK example (Message Box with ok Button)

# GTK docs

 - [GTK official](https://www.gtk.org/)
 - [GTK architecture](https://www.gtk.org/docs/architecture/)
 - [GTK  repository](https://gitlab.gnome.org/GNOME/gtk/)
 - [Cairo repository](https://gitlab.freedesktop.org/cairo/cairo)
 - [glib repository](https://gitlab.gnome.org/GNOME/glib/)
 - [gdk pixbuf repository](https://gitlab.gnome.org/GNOME/gdk-pixbuf/)
 - [pango repository](https://gitlab.gnome.org/GNOME/pango/)

# Study Tests

 - [First Steps](First-Steps)

# Canvas outside Browser

 - [node-canvas](https://github.com/Automattic/node-canvas)
 - [node-canvas](https://github.com/Haeri/elementalDraw)
 - [native-canvas](https://github.com/mcchatman8009/native-canvas)
 - [wasm-canvas](https://github.com/alextyner/wasm-canvas) <-- Not outside browser

# Using display server protocol

 - [Wayland wikipedia](https://en.wikipedia.org/wiki/Wayland_(protocol));
 - [X11 wikipedia](https://en.wikipedia.org/wiki/X_Window_System);

   - [wslg - Wayland/x11 in windows](https://github.com/microsoft/wslg)

   - [xming](https://sourceforge.net/projects/xming/)
   - [vcxsrv](https://sourceforge.net/projects/vcxsrv/)

