
[Monomial](#monomial-class)   [Polynomial](#polynomial-class)   [ComplexFunction](#complexFunction-class)  [Functions_GUI](#functions_GUI-class)

# Monomial Class
A monomial is an expression in algebra that consists of a coefficient(a), in our case, one variable(x) and a non negative integer exponent(b) in the form of ax^b. Ex: 2x^5, -x^3
Invalid input example a*x^b. 
Class Variables:(Each Monomial is built from) Coefficient, Power 

Implemented Functions:

• public monom(String S)- This function receives a simple string

• boolean checkBuildString( String s) - Receives a simple string from the above function and creates a new monomial in the shape of ax^b. An array is created by the split function either by “x^” or x. After the array is formed according to the length of the array a monomial is created. We gave each monomial a characteristic “isCreated” when a new valid string is inputed. If an invalid string is inputed, while the Double.parsedouble java functions try to convert the string into a number, it will throw an exception which will be caught using the Try and Catch function and print out “Invalid Monom” to the screen. Return true of false according to the string validation.

• void add(Monom m1)- Adds m1 to this monomial if they have the same power level. Also, the the given monomial is the zero monomial, then the given monomial becomes equal to Monom m1

• void subtract(Monom m1)- Subtracts m1 from this monomial if they have the same power level

• void multipy(Monom m1)- Multiplies this monom with m1

• void String toString()- Returns the existing monomial as a string

• boolean equals(Object obj)- Only if obj is an instance of polynom_able, tests if this monomial is logically equal to m1 by comparing their coefficient and power, checks if they are equal

• function initfromstring(String s)- receives a String in the form of a monomial, uses monom(String S) to initialize the monomial, returns a function of s value
  
# Polynomial Class

A polynomial is an extension of a monomial. It’s an expression consisting of monomials and connecting them through addition and subtraction operations. In the form of a1x^b1+a2x^b2-a3x^b3. Ex: 2x^7+x^3-2x, x^4-5x-6
The polynomial class is represented as a Linkedlist of Monoms

• public monom(String S)- Receives a string. A split function is used to separate the polynomial into an array string of monomials, either by “+” or “-”. Each monomial is checked using public monom(String S) function. If one monomial of the polynomial is incorrect “Invalid Monomial” will be printed to the screen as well as “Invalid Polynomial” and the polynomial will fail to be created.

• public double f(double x)- Given an x value, returns the f(x) value of this polynomial.

• public void add(Polynom_able p1)- Adds p1 to the given polynomial

• public void add(Monom m1)- Adds m1 to the given polynomial

• public void substract(Polynom_able p1)- Subtracts p1 from the given polynomial

• public void multiply(Polynom_able p1)- Multiplies the given polynomial with p1

• public void multiply(Monom m1)- Multiplies the given polynomial with m1

• public boolean equals(Object p1)- Only if p1 is an instance of polynom_able, tests if the given polynomial is logically equal to p1

• public boolean isZero()- Checks if the the given polynomial is zero by checking if the coefficient of each monomial in the linked list is zero

• public double root(double x0, double x1, double eps)- returns the root of the given polynomial with a given range and epsilon.

• public Polynom_able copy()- creates a deep copy of the given polynomial

• public Polynom_able derivative()- computes a new polynomial which is the derivative of the given polynomial

• public double area(double x0, double x1, double eps)- Returns the area of the given polynomial given a range and epsilon.

• public Iterator<Monom> iteretor() - Returns an iterator of monoms of the given polynomial

• public String toString()- Returns the existing polynomial as a string

• function initfromstring(String s)- receives a String in the form of a polynomial, uses polynom(String S) to initialize the polynomial, returns a function of s value


# ComplexFunction Class
Extension of the Monomial and Polynomial classes

Complex Function Class

A Complex Function is made up of two functions and a mathematical Operation (e.g addition, subtraction, max/min, etc.) that computes the two functions. Each function is made up an algebraic expression, a Monomial or Polynomial,  or a Complex Function. A Complex Function must include at least one function Ex: (Operation, Func1, Func2). 

Implemented Functions:

ComplexFunction- A Construction function (we have four different ones) that initializes the Complex Function with the given parameters.
			1. Doesn’t receive any parameters

			2. Receives all parameters, the operation is an enum Operation value
                           -If the Operation value is 'None' or 'Error the function throws an exception. it is not valid to have a Complex Function with func1 and func2 but without an operation value.   

			3. Receives all parameters, the operation is in string form
                          -If the Operation value is 'None' or 'Error the function throws an exception. it is not valid to have a Complex Function with func1 and func2 but without an operation value.  
 
                        4. Receives only one function, initializes func2 and Operation to be null

>function initFromString(String s)- Receives a string in the form of a complex function. Initiates the main 
Operation value, while checking its validity,  by finding the first open parenthesis. Then with recursion, finds the inner most function of Func1 and Func2 and initializes the algebraic expression as a Polynomial object. 
double f(double x)- Given an x value, computes the f(x) value of each function and returns the computed operation between the left and right side.

* >function copy()- creates a deep copy of the given Complex Function

* >plus(function f1)- initializes Operation ‘Plus’ between f1 and the given Complex Function

* >mul(function f1)- initializes Operation ‘Times’ between f1 and the given Complex Function

* >div(function f1)- initializes Operation ‘Divid’ between f1 and the given Complex Function

* >max(function f1)- initializes Operation ‘Max’ between f1 and the given Complex Function

* >min(function f1)-initializes Operation ‘Min’ between f1 and the given Complex Function

* >comp(function f1)- initializes Operation ‘Comp’ between f1 and the given Complex Function

* >function left(function f1)- returns the given f1 function if applicable, else throws an exception because you can't have an initialize a valid Complex Function without func1.

* >function right(function f1)- returns the given f2 function if applicable, else returns null

* >boolean equals(Object obj)- The function uses a for loop, only if the object is an instance of function, using the f(x) function, checks if the given Complex Function and Object have the same result for each x value, while -100<=x<=100. You can't actually check if two Complex Functions are equal to one another because there are an infinite amount of numbers

* >String toString()- returns the existing Complex Function as a string

# Functions_GUI class

The Functions_GUI class implements the interface functions that represents a collection of functions that we can save from to a file or read from a file and represent them in a graphic window. This class uses StdDraw library that implements all the functions we need to be able to open and draw in the graphic window.                                                                                          We used a LinkedList of type function as a way of linking all our different functions, that we want to add to the graphic window, together.

* >Functions_GUI()- initializes the LinkList ‘funds’

* >add(function e)- received a function and adds is to ‘funcs’ , returns true if the LinkedList changed as a result from the call. returns false if function e already existed and does not add it

* >addAll(Collection<? extends function> c)- Adds all of the elements in the specified collection to ‘funcs’ returns true if this collection changed as a result of the call

* >clear()- removes all of the elements from ‘funcs’
* >contains(Object o)- returns true if and only if ‘funcs’ contains at least one element e such that Objects.equals(o,e).

* >containsAll(Collection<?> c)- returns true if this collection contains all of the elements in the specified collection

* >isEmpty()- returns true if ‘funcs’ contains no elements

* >iterator()- returns an iterator over the elements in ‘funds’

* >remove(Object o)- removes a single instance of the specified element from ‘funcs’, if it is present 

* >removeAll(Collection<?> c)- removes all of ‘funcs’ elements that are also contained in the specified collection

* >retainAll(Collection<?> c)- retains only the elements in ‘funcs’ that are contained in the specified collection

* >size()- Returns the number of elements in this collection

* >toArray()- returns an array containing all of the elements in ‘funcs’

* >toArray(T[] a)- adds all elements of ‘funcs’ into an array of type and returns the array

* >initFromFile(String file)- initializes a new collection of functions from a given son file

* >saveToFile(String file)- saves a collection of functions to a given json file

* >drawFunctions(width,height,Range rx, Range ry,resolution)- draws all the functions in the collection in a GUI window using the given parameters for the GUI windo and the range & resolution

* >drawFunctions(String json_file)- draws all the functions in the collection in a GUI window using the given JSON file
* We built the JsonGui class to be able to read from the json_file with the given variables
        int width;
 	int height;
 	double [] rx;
 	double [] ry;
 	int resolution;	
* The json_file must write the key names as it's written here