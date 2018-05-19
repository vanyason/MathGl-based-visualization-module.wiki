Welcome to the **MathGl-based visualization module** wiki! Here you can find code examples and information about module structure 

# Module structure
![UML Diagram](https://github.com/vanyason/MathGl-based-visualization-module/blob/master/Screenshots/UML_Class_diagram)

***
## members of the hierarchy

### MathGLGraphics class 

Class is inherited from the MathGL library (mglDraw class). To draw something, class implements function `int draw (mglGraph* )` . All the visualization properties should be set inside this function. 

To approach this, **MathGLGraphics** provides abstractions: **MathGLGraphicsObjects** for drawing objects and **MathGLGraphicsFrameProperties** for drawing properties. These classes provide method `void draw(mglGraph *&gr)` (reference to a pointer) to be called inside `int MathGLGraphics::draw (mglGraph*)`

**MathGLGraphics** holds objects of **MathGLGraphicsObjects** and **MathGLGraphicsFrameProperties** in the lists. Each time a property or an object is added, corresponding list is pushed.

In the function `int MathGLGraphics::draw (mglGraph*)` lists are viewed in a loop and `void draw(mglGraph *&gr)` method is called

***
### MathGLGraphicsObjects class

This is the base class, created to provide something similar to the **Strategy pattern** inside **MathGLGraphics**. Purpose of this classes family - prepare data arrays for plotting

For each type of a function there is a concrete class, inherited from **MathGLGraphicsObjects**. 

***

### FunctionArg struct (not shown on the picture)

This struct is used to create most of the **MathGLGraphicsObjects** objects. It`s purpose is grouping range, dots amount and step in the one place 




# Usage examples

* [[Function with one argument]]
* [[Function with one argument using syntax parser ]]
* [[Function with two argument]]
* [[Function with two argument using syntax parser]]
* [[Animation]]
* [[Save to *.BMP image]]
# Known Issues 
[Check here](https://github.com/vanyason/MathGl-based-visualization-module/issues)
