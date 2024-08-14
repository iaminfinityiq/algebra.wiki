The Variable object is used to represent a variable.
<br>For example: `a = Variable("a")` represents a variable that has a name of "a".
<br>Note that the variable must contain only one character and not numbers!
<br>There is still one more argument for the Variable object, that is the `level` argument, which represents the index of the variable. If you don't provide the level argument, the level is automatically resets to 1
<br>For example: `a = Variable("a", 2)` represents a variable that has a name of "a" and has an index of 2, which is similar to a<sup>2</sup>.
<br>Its representation form is: `(Variable n level l)` where n represents the name and l represents the level (or the index)
<br>(you might also want to check out the Term, Number and Constant objects)