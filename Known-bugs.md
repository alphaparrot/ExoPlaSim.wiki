# Exoplasim does not function in Windows 10:

****
In Windows 10, exoplasim installs normally in python38, but 
example does not run

import exoplasim as exo

mymodel = exo.Model(workdir="mymodel_testrun",modelname="mymodel",resolution="T21",layers=10,ncpus=1)
mymodel.configure()
mymodel.exportcfg()
mymodel.run(years=100,crashifbroken=True)
mymodel.finalize("mymodel_output")





Traceback (most recent call last):
  File "exo1.py", line 3, in <module>
    mymodel = exo.Model(workdir="mymodel_testrun",modelname="mymodel",resolution="T21",layers=10,ncpus=1)
  File "C:\Users\himot\AppData\Local\Programs\Python\Python38\lib\site-packages\exoplasim-3.0.6-py3.8.egg\exoplasim\__init__.py", line 210, in __init__
    os.chdir(sourcedir)
OSError: [WinError 123] Tiedostonimen, hakemistonimen tai levynimen syntaksi ei kelpaa: ''
