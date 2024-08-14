The Term object is used to represent a list or tuple of Number, Variable or Constant objects. It only takes an argument, which is that list or tuple.
<br>For example: `A = Term([Number(5), Variable("z")])` represents a term representing `5z` in algebra.
<br>There are also 2 functions that come along with the Term object: simplify() and substitute(). For more information, please check out these functions.
<br>Its representation form is: [all the Numbers, Variables and Constants object representations]
<br>(you might also want to check out the Number, Variable and Constant objects)