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

## How to compile GTK

```bash
meson setup --prefix /opt/gtk --libdir /opt/cairo/lib/ --includedir /opt/cairo/include builddir
```