# CS-330 Computer Graphics and Visualization

Final project for CS 330 at Southern New Hampshire University, by M.T. The project is a 3D OpenGL scene rebuilt from a 2D photo of a computer desk.

## Files

- `7-1 Final Project Submission.zip`: the Visual Studio project for the 3D scene, with the source code, shaders and textures
- `Tariq_Maheen_CS330_Design_Decisions.docx`: the design decisions document, which explains how the scene was built and how to move around in it

## Reflection

### How do I approach designing software?

This project taught me to plan from a reference before writing any code. I broke the desk photo down into simple shapes, then decided which ones the basic meshes could handle and which needed their own geometry. The mug in the photo tapers toward the bottom, so instead of a plain cylinder I built the body by spinning a side profile around an axis, and I bent the handle along a Bezier curve. After feedback in Module Three, I also started giving each object its own C++ class and keeping sizes and colors in named constants. On future projects I want to keep doing this: work out the pieces first and get the structure right before I start on detail.

### How do I approach developing programs?

I worked in small steps and ran the scene after every change, so when something broke I knew exactly what caused it. Each milestone added one layer on top of the last: shapes, camera controls, textures and then lighting. My first mug was just a cylinder with a torus for a handle, and I rebuilt it once I saw how far it was from the photo. I also kept adjusting texture colors and light positions until the render looked close to the original. Over the milestones I went from editing one large file to writing short functions in separate classes, which made each later change faster and less risky.

### How can computer science help me reach my goals?

Vectors, matrices and transformations stopped being homework problems once I was using them to place, rotate and light objects, and that will help in later math-heavy and simulation courses. Professionally, these skills carry over to anything visual, like user interfaces, data visualization and engineering tools that display 3D models. Tracking down why something looked wrong on screen also got me better at debugging in general.

## AI acknowledgment

I used Claude (Anthropic) to help plan the code structure, debug problems and review my writing. I tested all of the code myself and can explain how each part works.
