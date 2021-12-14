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




Welcome to the ExoPlaSim wiki!

Exoplasim seems not run in Windows 10, because there are Unix/Linux shell commands in script!

Error comes when exoplasim python script will run:

Running ... 'spth' is not recognized as an internal or external command, operable program or batch file.

Traceback (most recent call last): File "ex9.py", line 247, in testplanet= exo.Earthlike(workdir="testplanet_run",modelname="TESTPLANET",ncpus=a_ncpus,resolution="T21") File "C:\Users\himot\AppData\Local\Programs\Python\Python38\lib\site-packages\exoplasim_init_.py", line 147, in init with open("sourcepath","r") as spf: FileNotFoundError: [Errno 2] No such file or directory: 'sourcepath'




