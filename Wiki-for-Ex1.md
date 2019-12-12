Wiki for Ex1: written by Noa Elram

In this project, I was asked after creating Monom's and Polynom's classes, to create complex functions that can be read from a text file,  and that can be presented by a graphic window.

Here, I shall explain each class and how it works.

**The Monom class** – in this class I have created the Monom object, which represents a simple Monom A∙X^b , A as a real number and b as a integer. This class implements the "function" interface which expands the serializable interface, that supports the mathematical operations such as adding, multiplication, the derivative operation and find the value at a point x.

It is made of constructors such as resetting the Monom to zero, a copy constructor,  a comparison function between one monom and another object C, and a comparison between one Monom and another Monom.

**The polynom class**– this class represents the polynom object which is made from a linkd list of Monom's that have mathematical operators between them , such as adding, multiplications, and other operations.

More functions are: if the input is a proper input of a polynom was made, the polynom's value at some X points, addition, multiplications, comparison to other objects, finding the polynoms root, copying the polynom, derivative, and more.

This class implements the polynom-able interface which describes a single polynom: A_1∙X^(b_1)+ A_(_2)∙X^(b_(_2) )+...A_n∙X^(b_n) 

**Complex Function Class** – This class implements the complex_function interface, which describes a function from the sort of y = g(f_1(x),f_2(x)) when f_1 and f_2 are functions and g is an operator like adding, multiplication, division, maximum, minimum, and composition.

Aside from this function there is also a function that checking if the input is correct, finding the middle part of the string, copying, comparing to an object and more.

The comparison function checks if whether two complex functions are the same, if the operators are the same, and if the left side of the object is the same as the other left part of the other objects, and the right side is the same as the right side of the other object. It is not possible to check whether for every X these functions are equal f(x) = obj.f(x), because it is not feasible.

Now in order to create a window of the graphical representation of the function, we used the stdDraw class which provides a basic option of adding paintings to the program, that can create points, line shapes and so on. With this class I could add the x and y axis, the colors in which the graph is made of, the font of the graph, radios from each point in the axis and so on.
In the json file that I added, I could state the length, width, x axis range, y axis range, and the resolution. In addition, I added the json library that helped to show the graphic window.

**Function_GUI class** – This is the class which performs the graphical execution. It implements the function interface, which represents a group of functions, which we added in the file,  read it from the file and then show them on a graph.

In this class there are the functions: The InitFromFile function uploads the content from the file that we need, saveToFile that saves the function into a file, and a function that draws all of the group functions in a window using the json file that contains all of the window parameters. 
Plus there is a function that reads the json file and reads the parameters from there, which is usde for the drawing. 

After running the code, a window will be opened with a drawing of the function that were created: mono's , polynom's or a complex function.

**Sources:**

StdDraw class – copyrights 2017, Robert Sedgewick and kevin wayn
 
External library – json – simple 1.1.jar
