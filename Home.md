# impress

**Cross platform GUI Library for Go**

## Proof of Concept Version

Notes:

- This project is still in the early stages of development and is not yet in a usable state.
- The project tested on Debian 9 and MacOS 10.13.

## Basic Principles of Library Building Design

- Performance of the application as well as native applications
- A convenient functions interface to simplify application program structure
- Using Go Project libraries to draw graphics ("image", "golang.org/x/image", etc)
- Limited use of other libraries (graphic, low-level or native)
- Creating a application without form designer or hard-coded widgets (it can be separate libraries)

## Contributing

First of all, welcome:

- any advice on the library design and principles
- help to correct grammatical and writing errors
- contribution in the near future

## Using

A cross-platform [mind-map application](https://github.com/codeation/lineation/) is being developed to check the library's applicability.

Currently, the library uses [GTK+ 3](https://www.gtk.org) for rendering, event collecting, etc. You should install `libgtk+-3.0` and packages that depend on GTK.

On Debian/ Ubuntu you can run:

```
sudo apt-get install libgtk-3-dev
```

Also [pkg-config](https://www.freedesktop.org/wiki/Software/pkg-config/) must be installed.

Stay tuned for more.