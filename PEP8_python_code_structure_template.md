```python # All sections here are in the order you should ALWAYS use

''' AN OVERVIEW:

IMPORTS
	builtint libraries
	3th party libraries
	local libraries
CONSTANTS
CLASSES
FUNCTIONS
OTHER CODE

'''

## IMPORTS

# Start with builtin python libraries
import sys # All libraries go on a single single
import os
from os import mkdir, path # You can import submodules on the same line

# After builtins come 3th party libraries (the ones you install with pip)
import numpy as np
import matplotlib.pyplot as plt

# Finally, import the local libraries, i.e. libraries you've written yourself
from some_second_file import your_own_function

## CONSTANTS
'''
Constants are used for variables that do NOT change.
Constants are always uppercase
Contants should be defined before your function definitions, and can be 
used within functions.
Contants can greatly increase the readability of your code. For example,
the contacts LINE_NOISE_FS is immediatly clear, while the number 50 needs
some extra thought.
''' 

LINE_NOISE_FS = 50
FIGURE_SIZE = (16, 8)

## CLASSES

class your_class(inherited_parent_class):
	# One line between methods (remember that a function within a class is called a method)
	def __init__(self):
		pass

	def some_method(self):
		pass
					# two lines
					# between and after classes
class your_second_class(inherited_parent_class):

	class_constant = 1 # Class constants go here

	def __init__(self):
		pass
					# again, double
					# space after a class
def your_function(input_one, input_two=some_value):

	# See how I immidiately know why this line is here by using a well named constant?
	filtered_data = some_notch_filter(input_one, frequency_to_remove=LINE_NOISE_FS)  

def your_next_function(var_1,
					   keyword_arg_1=1,
					   keyword_arg_2=2):
	# If you have many function arguments,
	# considered lining them up
	return some_value
					# Two lines
					# after sections with functions

if __name__ == '__main__':
	'''using __name__ == '__main__' is good practice,
	   but might be unnecessary for the code we 
	   write. 
	   When you import a function, the whole script is run.
	   Without __name__=='__main__', the function calls at 
	   the bottom will also be run. This is usually not
	   what you want. Wrapping those function calls
	   in __name__=='__main__' will prevent that from 
	   happening.'''
	your_function()
	your_next_function()


```