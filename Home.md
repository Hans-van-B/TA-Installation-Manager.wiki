# Welcome to the TA-Installation-Manager wiki!
The TA Installation Manager aims to make creating technical application silent installations easier.

The TA-Installation-Manager makes use of the installer image supplied by the vendor.
By using their unmodified installer, customer support is guaranteed.

Customizing is done by using the methods supplied by the vendor.
That can be:
* command-line switches,
* ini files or xml files etc.
Department specific sections,
* environment variables,
* startup scripts
* patches
etc. can be added so that everything is installed in one package.

We assume you are using a shared directory to distribute the installation across your pc's and workstations, but this is not mandatory.

![Screenshot](https://github.com/Hans-van-B/TA-Installation-Manager/raw/main/TA-Installation-Manager/Img/Screenshot%202023-03-18%20154153.png)

The result is an installation directory with bat files and executables. You can easily create scripts like this yourself, but the TA-Installation-Manager does it a lot faster and it doesn't make typing errors ;)