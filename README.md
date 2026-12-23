# Ghoti.io Model

Load 3D model files in C, and write them back out. It reads Wavefront OBJ with
its MTL material files, STL, and OFF.

It is written in C17, works from C++, and is part of the
[Ghoti.io suite](https://github.com/Ghoti-io/suite). You get the points, faces
and materials as plain arrays. Drawing them is up to you.

**Contents:** [A first look](#a-first-look) · [Get it](#get-it) · [What's in the box](#whats-in-the-box) · [More examples](#more-examples) · [Good to know](#good-to-know) · [Learn more](#learn-more) · [Platforms](#platforms-and-status) · [Working on Model](#working-on-model)

## A first look

This program, `show.c`, reads a square from a string and prints its corners:

```c
#include <ghoti.io/model/model.h>
#include <stdio.h>
#include <string.h>

int main(void) {
  const char * text =
    "v 0 0 0\n"
    "v 1 0 0\n"
    "v 1 1 0\n"
    "v 0 1 0\n"
    "f 1 2 3 4\n";

  GMDL_Stream * stream = NULL;
  GMDL_Obj * obj = NULL;
  GMDL_Result result = gmdl_stream_create_memory(text, strlen(text), &stream);
  if (result == GMDL_OK) {
    result = gmdl_obj_load(stream, NULL, NULL, &obj);
  }
  gmdl_stream_destroy(stream);
  if (result != GMDL_OK) {
    fprintf(stderr, "%s\n", gmdl_result_string(result));
    return 1;
  }

  printf("%zu points, %zu face\n", obj->vertex_count, obj->face_count);
  for (size_t i = 0; i < obj->vertex_count; i++) {
    const GMDL_Obj_Vertex * v = &obj->vertices[i];
    printf("  %g %g %g\n", v->x, v->y, v->z);
  }

  gmdl_obj_free(obj);
  return 0;
}
```

It prints:

```text
4 points, 1 face
  0 0 0
  1 0 0
  1 1 0
  0 1 0
```

To read a file instead, call `gmdl_obj_load_file("teapot.obj", NULL, NULL, &obj)`.
You don't need a stream for that.

## Get it

Model comes with the Ghoti.io suite. Follow the
[suite's instructions](https://github.com/Ghoti-io/suite) to build and install
the libraries, then compile your program with:

```bash
cc -o show show.c $(pkg-config --cflags --libs ghoti.io-model-0)
```

The suite's "Use a library in your program" section covers the setup this
command needs.

## What's in the box

[`model.h`](include/ghoti.io/model/model.h) includes everything below.

| I want to... | Header | Start with |
| --- | --- | --- |
| Load an OBJ model | [`obj.h`](include/ghoti.io/model/obj.h) | `gmdl_obj_load_file()` |
| Load the materials that go with it | [`mtl.h`](include/ghoti.io/model/mtl.h) | `gmdl_mtl_load_file()`, `gmdl_mtl_find()` |
| Load an STL model | [`stl.h`](include/ghoti.io/model/stl.h) | `gmdl_stl_load_file()` |
| Load an OFF model | [`off.h`](include/ghoti.io/model/off.h) | `gmdl_off_load_file()` |
| Read a model that is already in memory | [`stream.h`](include/ghoti.io/model/stream.h) | `gmdl_stream_create_memory()` |
| Write a model out | The format's own header | `gmdl_obj_dump()`, `gmdl_mtl_dump()`, `gmdl_stl_dump()`, `gmdl_off_dump()` |

Every format works the same way: load it, use the arrays, and free it with that
format's `_free()` function.

## More examples

### Visit every face

OBJ faces can have any number of corners. The first four are in the face itself
and the rest are in `overflow`.

```c
#include <ghoti.io/model/model.h>
#include <stdio.h>

int main(int argc, char ** argv) {
  if (argc != 2) {
    fprintf(stderr, "usage: %s model.obj\n", argv[0]);
    return 2;
  }

  GMDL_Obj * obj = NULL;
  GMDL_Result result = gmdl_obj_load_file(argv[1], NULL, NULL, &obj);
  if (result != GMDL_OK) {
    fprintf(stderr, "%s\n", gmdl_result_string(result));
    return 1;
  }

  for (size_t i = 0; i < obj->face_count; i++) {
    const GMDL_Obj_Face * face = &obj->faces[i];
    printf("face %zu:", i);
    for (size_t c = 0; c < face->count; c++) {
      int32_t v = c < 4 ? face->vertex[c] : face->overflow[c - 4].vertex;
      if (v < 0 || (size_t)v >= obj->vertex_count) {
        printf(" (missing)");  // The file named a point it doesn't have.
      }
      else {
        printf(" %d", (int)v);
      }
    }
    printf("\n");
  }

  gmdl_obj_free(obj);
  return 0;
}
```

### Turn a text STL into a binary one

STL comes in two forms. Either one loads, and `gmdl_stl_dump()` writes the
binary form, which is usually smaller, unless you ask for text.

```c
#include <ghoti.io/model/model.h>
#include <stdio.h>

int main(void) {
  GMDL_Stl * stl = NULL;
  GMDL_Result result = gmdl_stl_load_file("part.stl", NULL, NULL, &stl);
  if (result == GMDL_OK) {
    FILE * out = fopen("part-binary.stl", "wb");
    result = out ? gmdl_stl_dump(stl, NULL, out) : GMDL_ERR_IO;
    if (out && fclose(out) != 0) {
      result = GMDL_ERR_IO;
    }
  }

  if (result == GMDL_OK) {
    printf("%zu triangles\n", stl->triangle_count);
  }
  else {
    fprintf(stderr, "%s\n", gmdl_result_string(result));
  }
  gmdl_stl_free(stl);
  return result == GMDL_OK ? 0 : 1;
}
```

[`examples/obj_info.c`](examples/obj_info.c) loads an OBJ file together with its
materials.

## Good to know

- **Check OBJ indices before you use them.** A file can name a point that isn't
  there, and it still loads, as the example above shows. OFF files with that
  mistake are refused.
- **Counting starts at 0.** OBJ files count from 1, but the loader has already
  converted the numbers. For a texture coordinate or a normal, -1 means there
  isn't one.
- **Materials are a separate file.** Loading an OBJ does not open it.
  `mtllib` holds its name, usually relative to the OBJ file.
- **Loaders put no limit on the size of a model** unless you set one, such as
  `max_vertices`, in that format's options. Do that for files you don't trust.
- **Programs disagree about odd files.** Functions such as
  `gmdl_obj_options_blender()` and `gmdl_stl_options_freecad()` fill in options
  that read a file the way that program does.
- **STL colors are off by default.** There are two ways of storing them, and the
  file doesn't say which. Pick one with `color_convention`.

## Learn more

- [OBJ and MTL](documentation/obj-mtl.md), [STL](documentation/stl.md) and
  [OFF](documentation/off.md): what is read, what is ignored, and every option
- [Development](documentation/development.md): adding a format, and testing

For the full reference, run `make docs` and open `docs/html/index.html`.

## Platforms and status

Model has not had its first release, so its API can still change. OFF files must
be the text kind; the binary kind is not read.

| Platform | State |
| --- | --- |
| Linux | The main platform, tested with every change |
| Windows | Has run on Windows 11, built with MinGW; tested less often than Linux. STL and OFF were added since then |
| macOS | Has build support, but no confirmed test results |

## Working on Model

Model needs one other library, [CUtil](https://github.com/Ghoti-io/cutil), for
memory, files and growing arrays. The suite installs it for you. The tests also
need [GoogleTest](https://github.com/google/googletest), and the fuzzers need
Clang.

From the directory that holds `suite/` and `libs/`, after a local install:

```bash
export PKG_CONFIG_PATH="$PWD/.local/share/pkgconfig"
make -C libs/model test PREFIX="$PWD/.local"
```

| Command | What it does |
| --- | --- |
| `make test` | Runs the tests |
| `make test-asan` | Runs them with memory and undefined-behavior checks |
| `make examples` | Builds the example program |
| `make fuzz` | Feeds the loaders random input |
| `make help` | Lists everything else |

## License

LGPL-3.0-only. See [COPYING.LESSER](COPYING.LESSER) for the license, and
[COPYING](COPYING) for the GPL text it is written as additional permissions
on top of.

Contributions are not being accepted at this time; see
[CONTRIBUTING.md](CONTRIBUTING.md) for what is useful instead.
