<img src='https://user-images.githubusercontent.com/108068440/175941885-756a9467-f004-4254-a63d-bb2b434841a7.png' height='61px' width='auto'>

# Getting started with pysvl


## Install pysvl

pysvl is currently only on pypi <br>
use command

> pip install pysvl

to install pysvl ( [see pypi](https://pypi.org/project/pysvl/) )

----

## brief

pysvl has three submodules, namely

1. ## _**main**_
    this module is loaded when you import pysvl <br>
    this is the main module
    > import pysvl

2. ##  _**realtime**_
    this module is loaded when you import pysvl.realtime <br>
    this module is used for fast calculations
    > import pysvl.realtime

3. ## _**vehicle**_
    this module is loaded when you import pysvl.vehicle <br>
    this module has preset flight data and other data related to rockets and space vehicles 
    > import pysvl.vehicle


----

## getting version

to know version of your pysvl library, run this code

> import pysvl <br>
> print(pysvl.&#95;&#95;version&#95;&#95;)

or use to get version as string

> pysvl.&#95;&#95;version&#95;&#95;


----

## updating pysvl

to update your pysvl library, run this command

> pip install pysvl --upgrade
