# First Steps

emsdk activation

```bash
source ../../emsdk/emsdk_env.sh
```

## How to compile Cairo WASM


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
# /configure --prefix=/opt/cairo 
./configure --prefix=/opt/cairo --enable-static -without-x --disable-irectfb --disable-win32 --disable-svg --enable-png --disable-interpreter --disable-xlib-xcb --disable-xcb --disable-xcb-shm

./configure --prefix=/opt/cairo --enable-static -without-x --disable-irectfb --disable-win32 --disable-svg  --enable-png --disable-interpreter --disable-xlib-xcb --disable-xcb --disable-xcb-shm --enable-pdf=no --enable-ps=no --enable-xlib-xrender=no
make

sudo make install

```

I neede to make a change in the file `cairo/src/Makefile.in`. Inside the section `am__objects_26` I replaced the `$(am__objects_24)` mention by `cairo-pdf-operators.lo cairo-pdf-shading.lo`. The reason is because `am__objects_24` contains also the `cairo-tag-attributes.lo` which was causing the problem and it is not needed by `am__objects_26`.

## How to compile GTK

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

