# Rustbeam wiki

I'm writing this ray tracer for fun, and also as my first project in the [Rust programming language](https://www.rust-lang.org/).
I will use the test-driven development process, to increase the chances of writing a good design.
One of my goals is to write cross-platform code, so I will use the SDL library to manage video, input, and so on.

## Progress

1. Write a very simple program that just opens a window of fixed size. This is just to test that SDL is correctly set up.
1. Next, fill the window with black pixels, and save the contents to a PNG file. This is to test that image file output works.
1. Next, start writing the simplest possible ray tracer. It will only handle one point light source, and there will be no reflection or transmission of rays. This version will be fully serial, processing only one ray at a time.

## Further ideas

* Several light sources
* Reflection
* Refraction
* Multi-threading
* GPU implementation
* Global illumination