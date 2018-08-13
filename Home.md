# Welcome to the Python-Decorator wiki!

Decorate a function:

Adding functionality to existing function is a cumbersome job:

Solution: On/off switch to bring that functionality to in effect or not

By using @some_decorator prior to function definition. if we don't need that addition fucntion then just delete the one line

* If we define a function and then assigned it a variable, then delete the original function. When try to execute the variable, we will still find the desired result since a copy of the whole function gets stored into the variable:

def hello():
    print("hello!")

greet = hello

del hello

greet()

result: 'Hello!'


* Return a function within a function:

def hello(name = 'jose'):
    print("The hello function is executed")
    def greet():
        return "\t this is greet function inside hello!"
    def welcome():
        return "\t this is welcome function inside hello!"
    print("I am going to return a function")

If we execute just "hello()", then we will get just the two prints as output since both greet and welcome function has the scope within function hello

let's do this way:

def hello(name = 'jose'):
    print("The hello function is executed")
    def greet():
        return "\t this is greet function inside hello!"
    def welcome():
        return "\t this is welcome function inside hello!"
    print("I am going to return a function")
    print(greet())
    print(welcome())

Result:

The hello function is executed
 this is greet function inside hello!
 this is welcome function inside hello!
I am going to return a function


Now let's assign the whole function to a variable and see how we are going to access both greet and welcome function:

def hello(name = 'jose'):
    print("The hello function is executed")
    def greet():
        return "\t this is greet function inside hello!"
    def welcome():
        return "\t this is welcome function inside hello!"
    print("I am going to return a function")
    if name == 'jose':
       return greet
    else:
       return welcome


Assign to a variable:

my_new_func = hello('jose')

execute the variable:

my_new_func()

Result:

'\t this is greet function inside hello!'


one more example:

def cool():

    def supercool():
        return 'I am very cool'
    return supercool

some_func = cool()

some_func()


* Function as an argument in function:

def hello():
    print('hello Jose!')

def other(some_other_func):
    print("Inside Other function!")
    return(some_other_func())

Execution:

other(hello)

result:

Inside Other function!
hello Jose!


* Using decorator:

def new_decorator(origin_func):
    def wrap_func():
        print("before decorator")
        origin_func()
        print("after decorator")
    return wrap_func

def func_needs_decorator():
    print("I want to be decorated!!")

assign_var = new _decorator(func_needs_decorator)

assign_var()

Result:

before decorator
I want to be decorated!!
after decorator

OR 

@new _decorator
func_needs_decorator()

Result:

before decorator
I want to be decorated!!
after decorator

