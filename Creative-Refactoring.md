# Creative Refactoring

## More Realistic

![Preview of raindrops](https://media.giphy.com/media/Jb8XXHhcJsLDbV3h9R/giphy.gif)

1. **Added a surface**

There is a point where the raindrop strikes the surface. The surface height varies with position on the z axis.

2. **Added a splash mark**

We created a new splash class to create a visual splash effect, and added a splash member to the drop class. When the drop hits the surface the splash is initialized with the x, y and z coordinates of the drop. 

The Splash mark is composed of diagonal lines with stroke weights and lengths depending on the z coordinate. Therefore, splashes further away will be smaller than rain splashes in the front.

## Depth Perception

![Preview of Depth Perception](https://media.giphy.com/media/Jb8XXHhcJsLDbV3h9R/giphy.gif)

To add a depth perception effect into purple rain, rain falls slower and with less acceleration in the back. This creates an illusion of depth in a 2D scene.

1. **More distant drops fall more slowly**

The initial speed of the drop is mapped to the z coordinate. Closer drops fall faster.

2. **More distant drops accelerate less**

The acceleration of the drop is mapped to the z coordinate dependant on how close it is to the screen. The closer the drop is, the faster it accelerates towards the ground. Acceleration is getting added each time this.fall function is called. 

