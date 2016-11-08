This page describes how to set up the environment, to run the aiohttp three project template.

## Python
Unless already installed, it is necessary to install [Python >= 3.4.2](https://www.python.org/downloads). aiohttp requires the latest versions of Python because it utilizes its latest features.

## Preparing the Python environment
To prepare the Python development environment, it is necessary to:
* create a Python virtual environment
* satisfy some system requirements
* install the required packages

### Note for beginners:
A Python virtual environment is a local interpreter that allows to install dependencies without polluting the global Python interpreter. There are different ways to create virtual environments (virtualenv; -m venv) and to install packages (pip install; easy_install), which may be confusing at the beginning. For further information about virtualenv and pip, the lecture of this detailed article is recommended: [A non-magical introduction to Pip and Virtualenv for Python beginners](http://www.dabapps.com/blog/introduction-to-pip-and-virtualenv-python/). In this article, the approach using **virtualenv** is described; the other approach using the **venv** module is similar, presenting only few differences.
pip stands for "Python installer Po" and is the commonly used package manager for Python. Installing dependencies using pip is straightforward and fast.

## System requirements
Although installing Python is easy, third party packages sometimes have extra requirements that are not obvious. This section lists the Windows and Linux system requirements to run the project template.

### Windows
* pycrypto requires C++ Tools for Windows (see note below)

### Ubuntu 16.04
* the Python driver for PostreSQL fails during installation, this can be fixed by installing the following package, like described in [this StackOverflow answer](http://stackoverflow.com/a/11848811):
```bash
apt-get install libpq-dev
```
* pycrypto requires the python-dev tools to be installed. python3-dev should be installed for Python3

## Creating the Python virtual environment
This guide explains how to prepare the Python development environment using the built-in venv module and pip.
Assuming that the aiohttp-three-template repository was cloned in the local machine, and that Python >= 3.4.2 is installed in the host:

1. open a cmd / terminal in the root folder of the cloned repository
2. to create a virtual environment in a folder called **env**, run:
```bash
# Linux distribution with python3 PATH name assigned to Python 3
python3 -m venv env

# Windows
py -3 -m venv env
```
4. restore dependencies, using the provided _requirements.txt_:
```bash
# Linux:
env\bin\pip install -r requirements.txt      

# Windows:
env/Scripts/pip install -r requirements.txt
```
**Note for Windows users**:

Installing the Crypto package under Windows is a bit more complicated than in Linux, as it requires C++ tools to be installed.
I found that the easiest way to use Crypto with Python 2.x under Windows (without C++) is to use easy_install and the package provided by voidspace.org.uk:
```bash
easy_install http://www.voidspace.org.uk/downloads/pycrypto26/pycrypto-2.6.win32-py2.7.exe
```

## Setting up PostgreSQL
TODO