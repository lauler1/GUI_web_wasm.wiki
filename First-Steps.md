# First Steps

emsdk activation

```bash
source ../../emsdk/emsdk_env.sh
```

## How to compile Cairo WASM

Repository:

```bash
$ git remote -v
origin  https://github.com/freedesktop/cairo.git (fetch)
origin  https://github.com/freedesktop/cairo.git (push)

$ git show
commit 8f1190dc825ad9ca805c39025dcbcb9aed8b496d (HEAD -> master, origin/master, origin/HEAD)
Merge: 0a111ad1f 392b2b02f
Author: Uli Schlachter <psychon@znc.in>
Date:   Fri Oct 28 13:06:36 2022 +0000

    Merge branch 'remove-explicit-dependency-on-libssp' into 'master'
    
    Remove explicit dependency on libssp
    
    See merge request cairo/cairo!360

```

From [this forum](https://gitlab.freedesktop.org/cairo/cairo/-/issues/527) I got:

```bash
emconfigure ./configure --prefix=/opt/wasm --enable-static -without-x --disable-xlib --disable-xlib-xrender --disable-directfb  --disable-win32 --disable-pdf --disable-ps --disable-svg --enable-script=no --enable-png  --disable-interpreter --disable-xlib-xcb --disable-xcb --disable-xcb-shm --enable-ft --enable-fc=no ax_cv_c_float_words_bigendian=no FREETYPE_CFLAGS='-I/opt/android/include/freetype2' FREETYPE_LIBS='-L/opt/wasm/lib -lfreetype' png_CFLAGS='-I/opt/wasm/include' png_LIBS='-L/opt/wasm/lib -lpng16' pixman_CFLAGS='-I/opt/wasm/include/pixman-1' pixman_LIBS='-L/opt/wasm/lib -lpixman-1' LDFLAGS="-L/opt/wasm/lib -lz" CFLAGS="-I/opt/wasm/include" CPPFLAGS="-I/opt/wasm/include"
```

Again in a easier form:
```
emconfigure ./configure
--prefix=/opt/wasm
--enable-static -without-x
--disable-xlib
--disable-xlib-xrender
--disable-irectfb
--disable-win32
--disable-pdf
--disable-ps
--disable-svg
--enable-script=no
--enable-png
--disable-interpreter
--disable-xlib-xcb
--disable-xcb
--disable-xcb-shm
--enable-ft 
--enable-fc=no
ax_cv_c_float_words_bigendian=no 
FREETYPE_CFLAGS='-I/opt/android/include/freetype2'
FREETYPE_LIBS='-L/opt/wasm/lib -lfreetype'
png_CFLAGS='-I/opt/wasm/include' 
png_LIBS='-L/opt/wasm/lib -lpng16'
pixman_CFLAGS='-I/opt/wasm/include/pixman-1'
pixman_LIBS='-L/opt/wasm/lib -lpixman-1'
LDFLAGS="-L/opt/wasm/lib -lz"
CFLAGS="-I/opt/wasm/include"
CPPFLAGS="-I/opt/wasm/include"

```
I used the previous configuration as a starting point to my own configuration. I first used:

```bash
./configure --prefix=/opt/cairo --enable-static -without-x --disable-irectfb --disable-win32 --disable-svg  --enable-png --disable-interpreter --disable-xlib-xcb --disable-xcb --disable-xcb-shm --enable-pdf=yes --enable-ps=yes --enable-xlib-xrender=yes

make

sudo make install

```

Unfortunately, GTK complains if `--enable-pdf=yes --enable-ps=yes --enable-xlib-xrender=yes` are not set.

## How to compile gdk-pixbuf

Repository:

```bash

```

To compile:

```bash

```

## How to compile Glib

Repository:

```bash

```

To compile:

```bash

```

## How to compile Pango

Repository:

```bash

```

To compile:

```bash

```

## How to compile harfbuzz

Repository:

```bash

```

To compile:

```bash

```


## How to compile GTK

Repository:

```bash
$ git remote -v
origin  https://gitlab.gnome.org/GNOME/gtk.git (fetch)
origin  https://gitlab.gnome.org/GNOME/gtk.git (push)

$ git show                                                                                                                                                                                                                                
commit 2daea9e459674b07a46a51e4188dac6f2dde769e (HEAD -> main)
Merge: 2d48793641 e07f8ef506
Author: Matthias Clasen <mclasen@redhat.com>
Date:   Fri Nov 11 10:29:00 2022 +0000

    Merge branch 'focus-no-parent' into 'main'
    
    focus: fall back to old behaviour if we didn't focus anything
    
    See merge request GNOME/gtk!5189

```

To compile:

```bash
meson setup --prefix /opt/gtk --libdir /opt/cairo/lib/ --includedir /opt/cairo/include builddir
cd builddir
ninja
sudo ninja install
```

To use the Cairo version compiled in the section before, set `LD_LIBRARY_PATH`:

```bash
D_LIBRARY_PATH=/opt/cairo/lib:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH
```

You can check the pahts for all libraries using `ldd App_file`, e.g.:

```bash
cd gtk/builddir/demos/widget-factory
ldd ./gtk4-widget-factory
```
You will see something like:

```bash
...
libgtk-4.so.1 => /opt/cairo/lib/libgtk-4.so.1 (0x00007fde6df11000)
...
libgraphene-1.0.so.0 => /opt/cairo/lib/libgraphene-1.0.so.0 (0x00007fde6d8c5000)
...
libcairo.so.2 => /opt/cairo/lib/libcairo.so.2 (0x00007fde6d682000)
...
libcairo-gobject.so.2 => /opt/cairo/lib/libcairo-gobject.so.2 (0x00007fde6d65b000)
...
libcairo-script-interpreter.so.2 => /opt/cairo/lib/libcairo-script-interpreter.so.2 (0x00007fde6d0d5000)
...
```

