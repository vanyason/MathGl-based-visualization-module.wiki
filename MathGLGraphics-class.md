# MathGLGraphics class 

Class is inherited from the MathGL library (mglDraw class). To draw something, class implements function `int draw (mglGraph* )` . All the visualization properties should be set inside this function. 

To approach this, **MathGLGraphics** provides abstractions: [[MathGLGraphicsObjects class]] for drawing objects and [[MathGLGraphicsFrameParametres]] for drawing properties. These classes provide method `void draw(mglGraph *&gr)` (reference to a pointer) to be called inside `int MathGLGraphics::draw (mglGraph*)`

**MathGLGraphics** holds objects of [[MathGLGraphicsObjects class]] and [[MathGLGraphicsFrameParametres]] in the lists. Each time a property or an object is added, corresponding list is pushed.

In the function `int MathGLGraphics::draw (mglGraph*)` lists are viewed in a loop and `void draw(mglGraph *&gr)` method is called