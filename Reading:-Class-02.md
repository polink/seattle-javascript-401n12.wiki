##Reads
https://medium.com/javascript-scene/3-different-kinds-of-prototypal-inheritance-es6-edition-32d777fa16c9

Object Delegation/Differential Inheritance
Concatenative Inheritance/Cloning/Mixins
Composition>Inheritance

https://github.com/getify/You-Dont-Know-JS/blob/master/this%20%26%20object%20prototypes/ch3.md


##Skims

New
Inheritance/Prototype Chain
This 


##Video

Javascript Context Tutorial - What makes Javascript Weird...and Awesome Pt5


Context = this

'this' runs within the context that it sits on

Hence:
    1 function foo() {
    2     console.log(this);
    3 }
    4 
    5 foo();

This outputs the Window object that houses the function.









And this does not equal object!


Call, apply, and bind can change the context that 'this' fires in

###Call
	• Also takes arguments of a function as parameters, after initial

###Apply
	• Takes in context, then an array

###Bind
	• Applies context to variables tied to function
		var myBoundFoo = obj.foo.bind(window);
		myBoundFoo(); // window is true!
		obj.foo(); // window is false!
		
		
After, showed an examples of using 'this' in jQuery.
