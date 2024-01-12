# Python

Writing code is a big part of your PhD. It is essential to write clean and organized code, as you will be collaborating with colleagues, and sharing it with the scientific community at publication. 

# Code management

All code is organized with Git and shared at Github. 
Collaborative projects are hosted on our [lab github](https://github.com/neuralinterfacinglab)
Personal or smaller projects can be hosted on your personal github. 

* [Get started with Git](https://docs.github.com/en/get-started/quickstart)
* [Git in 10 minutes](https://eglerean.wordpress.com/2016/04/19/git-in-10-minutes/)
* [Adding locally hosted code to github](https://docs.github.com/en/free-pro-team@latest/github/importing-your-projects-to-github/adding-an-existing-project-to-github-using-the-command-line)


## Virtual Environments

We mainly work in Python, and use the anaconda environment to manage it.

We recommend the full [Anaconda](https://www.anaconda.com/) distribution (recommended for beginners) which includes a GUI for package management, or the minimum version [Miniconda](https://docs.conda.io/projects/miniconda/en/latest/)

It is recommended to create a seperate programming environment for each project you are working on. An environment is a separate installation of python and required libraries. Using environments has [many benefits](https://pyjourney.com/getting-started-with-python/python-virtual-environments-why-and-how-to-use-them/) (here they use the `venv` package for environment. They work the same as anaconda environments.)

### IDEs
To write and debug code, you need an Integrated Development Environment, or IDE. There are many options, and the best one is your own preference, but we like [VSCode](https://code.visualstudio.com/).

## Learning to code
Get the basics down first, then the best way to learn is by doing it! Ask your collegues for help!

* [Codecademy](https://www.codecademy.com/learn/learn-python-3)
* [Coursera](https://www.coursera.org/specializations/python#howItWorks)
* [Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/), by Jake vd Plas, organised in Jupiter notebooks.

## Styleguides

To standardize coding practices and improve readability, coding styleguides exists and are worth adhering too. For python, these are called the [Python Enhancement Proposals or PEPs](https://peps.python.org/). Following these PEPs will improve your own code a lot, provide structure and most imporantly, improve readbility for yourself and others!

* [A brief introduction to PEP 8](https://realpython.com/python-pep8/)
* [The complete styleguide](https://www.python.org/dev/peps/pep-0008/)
* [A cheatsheet template](/software_and_services/PEP8_python_code_structure_template.md)

There are also plugins called linters that check your code for adherence to the style guides. They dont always fit your needs, but can definitely help to learn writing cleaner code.

# Python modules we like
* Itertools
* Pathlib
* Numpy
* Scipy
* Matplotlib
* Scikit-learn

# Miscellaneous Links

*  [Case Studies in Neural Data Analysis](https://elifesciences.org/labs/f779833b/python-for-the-practicing-neuroscientist-an-online-educational-resource)
* [Simple GUIs with TKinter](https://realpython.com/python-gui-tkinter/)
* [Scripts to get started with our sEEG data](https://github.com/c-herff/GettingStarted) 