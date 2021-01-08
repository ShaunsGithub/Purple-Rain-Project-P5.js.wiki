# Creative Refactoring

## More Realistic

![Preview of Food Creation change](https://media.giphy.com/media/Jb8XXHhcJsLDbV3h9R/giphy.gif)

1. **Added a surface**

There is a point where the raindrop strikes the surface. The surface height varies with position on the z axis.

2. **Added a splash mark**

We created a new splash class to create a visual splash effect, and added a splash member to the drop class. When the drop hits the surface the splash is initialized with the x, y and z coordinates of the drop. 

The Splash mark is composed of diagonal lines with stroke weights and lengths depending on the z coordinate. Therefore, splashes further away will be smaller than rain splashes in the front.

## 
