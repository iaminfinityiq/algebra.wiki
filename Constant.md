The Constant object is used to represent a variable with an assigned value.
<br>For example: `a = Constant("a", 5)` represents a constant that has a name of "a" and value of 5.
<br>Note that the variable must contain only one character and not numbers!
<br>There is still one more argument for the Constant object, that is the `level` argument, which represents the index of the variable. If you don't provide the level argument, the level is automatically resets to 1. If you don't provide the value argument, the value automatically resets to 0.
<br>For example: `a = Constant("a", 69, 2)` represents a variable that has a name of "a", which has a value of 69 and an index of 2, which is similar to a<sup>2</sup>, representing 69<sup>2</sup>.
<br>Its representation form is: `(Constant n value v level l)` where n represents the name, v represents the value and l represents the level (or the index)
<br>(you might also want to check out the Term and Variable objects)