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


