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

## How to compile Glib

Repository:

```bash
$ git remote -v                                                                  
origin  https://github.com/GNOME/glib (fetch)
origin  https://github.com/GNOME/glib (push)

$ git show                                                                          
commit c1a4aca7433907555beb814210c5034b6bd3ce82 (HEAD -> main, origin/main, origin/HEAD)
Merge: 66bb4ab8cc 20266f6089
Author: Simon McVittie <simon.mcvittie@collabora.co.uk>
Date:   Wed Nov 16 18:41:07 2022 +0000

    Merge branch 'coverity-build' into 'main'
    
    gmodule: Fix redeclaration of symbol
    
    See merge request GNOME/glib!3075
```

To compile:

```bash
meson setup  --prefix=/opt/glib builddir

cd builddir

ninja

sudo ninja install
```

## How to compile gdk-pixbuf

Repository:

```bash
$ git remote -v
origin  https://github.com/GNOME/gdk-pixbuf.git (fetch)
origin  https://github.com/GNOME/gdk-pixbuf.git (push)

$ git show                                                                          
commit da8aa8352adff2836b1aba5f8a291e5b6e27dd1b (HEAD -> master, origin/master, origin/HEAD)
Author: Emmanuele Bassi <ebassi@gnome.org>
Date:   Tue Oct 25 17:54:37 2022 +0100

    Post-release version bump to 2.42.11

diff --git a/meson.build b/meson.build
index 8a16c8f97..6fe47a29d 100644
--- a/meson.build
+++ b/meson.build
@@ -1,5 +1,5 @@
 project('gdk-pixbuf', 'c',
-  version: '2.42.10',
+  version: '2.42.11',
   license: 'LGPL-2.1-or-later',
   default_options: [
     'buildtype=debugoptimized',
```

To compile:

```bash

```

## How to compile Pango

Repository:

```bash
$ git remote -v                                                                 
origin  https://gitlab.gnome.org/GNOME/pango.git (fetch)
origin  https://gitlab.gnome.org/GNOME/pango.git (push)

$ git show                                                                     
commit d616f88dbb6dd5360eebf8ab42884fb90583218b (HEAD -> main, origin/main, origin/HEAD)
Merge: 34d2d850 22127fbb
Author: Matthias Clasen <mclasen@redhat.com>
Date:   Tue Oct 18 01:48:00 2022 +0000

    Merge branch 'fix-707' into 'main'
    
    Windows: Fix builds using HarfBuzz as subproject
    
    Closes #707
    
    See merge request GNOME/pango!649

```

To compile:

```bash

```

## How to compile harfbuzz

Repository:

```bash
$ git remote -v                                                              
origin  https://github.com/harfbuzz/harfbuzz.git (fetch)
origin  https://github.com/harfbuzz/harfbuzz.git (push)

$ git show                                                              
commit 85e0be13575d1342645867bc1a788e13e196594f (HEAD -> main, origin/main, origin/HEAD)
Author: Behdad Esfahbod <behdad@behdad.org>
Date:   Sun Nov 13 17:28:09 2022 -0700

    [vector/array] Add simple test for sorted size

diff --git a/src/test-array.cc b/src/test-array.cc
index 6c888138e..0acf73b61 100644
--- a/src/test-array.cc
+++ b/src/test-array.cc
@@ -70,6 +70,8 @@ test_reverse_invalid ()
 int
 main (int argc, char **argv)
 {
+  assert (sizeof (hb_array_t<int>) == sizeof (hb_sorted_array_t<int>));
+
   test_reverse ();
   test_reverse_range ();
   test_reverse_invalid ();
diff --git a/src/test-vector.cc b/src/test-vector.cc
index 37bec309d..0a0ce40a2 100644
--- a/src/test-vector.cc
+++ b/src/test-vector.cc
@@ -32,6 +32,7 @@
 int
 main (int argc, char **argv)
 {
+  assert (sizeof (hb_vector_t<int>) == sizeof (hb_sorted_vector_t<int>));
 
   /* Test copy constructor. */
   {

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
export CFLAGS="-I/opt/cairo/include/  -I/opt/glib/include/glib-2.0/" && export LDFLAGS="-L/opt/cairo/lib/ -L/opt/glib/libx86_64-linux-gnu/"
meson setup --prefix /opt/gtk  builddir

meson setup --prefix /opt/gtk --libdir "/opt/cairo/lib/:/opt/glib/libx86_64-linux-gnu/" --includedir "/opt/cairo/include/:/opt/glib/include/glib-2.0/" builddir
cd builddir
ninja
sudo ninja install
```

To use the Cairo and GLib versions compiled in the section before, set `LD_LIBRARY_PATH`:

```bash
LD_LIBRARY_PATH=/opt/cairo/lib:/opt/glib/lib:$LD_LIBRARY_PATH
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

