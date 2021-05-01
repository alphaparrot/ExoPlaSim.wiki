Welcome to the ExoPlaSim wiki!

Exoplasim seems not run in Windows 10, because there are Unix/Linux shell commands in script!

Error comes when exoplasim python script will run:

--------------------------------------------

Running ...
'spth' is not recognized as an internal or external command,
operable program or batch file.

Traceback (most recent call last):
  File "ex9.py", line 247, in <module>
    testplanet= exo.Earthlike(workdir="testplanet_run",modelname="TESTPLANET",ncpus=a_ncpus,resolution="T21")
  File "C:\Users\himot\AppData\Local\Programs\Python\Python38\lib\site-packages\exoplasim\__init__.py", line 147, in __init__
    with open("sourcepath","r") as spf:
FileNotFoundError: [Errno 2] No such file or directory: 'sourcepath'

