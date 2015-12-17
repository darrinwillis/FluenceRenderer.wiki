# The report can be found [HERE](https://github.com/darrinwillis/FluenceRenderer/wiki/Project-Report)
## Fluence Renderer Proposal - Darrin Willis (dswillis)
This is a 2D fluence renderer, which uses ray tracing to generate realistic looking 2D images simulating light.

Project direction is heavily inspired by work of Benedikt Bitterli at https://benedikt-bitterli.me/tantalum/
![](https://benedikt-bitterli.me/tantalum/thumb/teaser-1.jpg)
## Proposed Implementation steps
1. First I will adapt the Assignment 1 SVG renderer to have light sources as a designated object
2. Light lines will be rendered to emit from the light sources
3. Intersection between these lines and objects will be able to be detected
4. A 2D version of BVH will be added to accelerate intersection
5. Add fluence rendering to show lightness
6. Add indirect lighting to the renderer
7. Add absorption, refraction, reflection brdfs
8. Add spectrum-based scattering to produce prism scattering effects
9. Add dynamic visualization so partially raytraced images can be viewed (maybe sooner?)

It is not clear how much effort the above steps will take, so as many as possible will be implemented, but likely not all of them.