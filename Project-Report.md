## Fluence Renderer Project Report
### Darrin Willis - dswillis
This project implemented the infrastructure of a 2D ray-tracer.

Initially, it had fairly lofty goals of reproducing (this project)[https://benedikt-bitterli.me/tantalum/], however 
that ended up indeed being too lofty.

![](http://i.imgur.com/ChG0PAe.png)

The renderer combined the pathtracer from assignment 3 with the 2D nature of assignment 4. This ended up being a greater undertaking than originally anticipated.

### How to Run
    $ cd asst5
    $ mkdir build
    $ cd build
    $ cmake ..
    $ make && ./pathtracer

or

    $ cd asst5
    $ mkdir build && cd build && cmake .. && make && ./pathtracer

### Project Status
This project originally intended on implementing several different BRDFs, but instead ended up 
implementing simple intersection detection and primitive intersection accelerating using a modified version of a BVH for 2-dimensional primitives. It also appropriately scales ray weightings based off of the number of rays.

Some immediate and obvious improvements to the code would involve greater user control over the rendering pipeline through dynamic sampling rates and improved sped through more appropriate use of the OpenGL pipeline, since the current implementation is quite inefficient. Another feature would be indirect ray tracing, which would rely on some bug fixes with regards to the intersection code.
