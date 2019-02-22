# Rustbeam wiki

I'm writing this ray tracer for fun, and also as my first project in the [Rust programming language](https://www.rust-lang.org/).
I will use the [test-driven development](https://en.wikipedia.org/wiki/Test-driven_development) process, to increase the chances of writing a good design.
One of my goals is to write cross-platform code, so I will use the [SDL](https://www.libsdl.org/) library to manage video, input, and so on.

## Progress

1. Write a very simple program that just opens a window of fixed size. This is just to test that SDL is correctly set up.
1. Next, fill the window with black pixels, and save the contents to a PNG file. This is to test that image file output works.
1. Next, start writing the simplest possible ray tracer. There will be no light sources, no reflection or transmission of rays. This version will be fully serial, processing only one ray at a time. Each object that is to be rendered has a single color. The color of a pixel is calculated by sending a ray from the camera, through the pixel centre, and stopping at the first intersection of an object in the scene. The color of the object that the ray intersects is assigned to the pixel.

## Further ideas

* Light sources
* Reflection
* Refraction
* Materials
* Gamma correct rendering
* Multi-spectral rendering
* Multi-threading
* GPU implementation
* Global illumination
* Use interval (or affine) arithmetics and for finding ray intersections