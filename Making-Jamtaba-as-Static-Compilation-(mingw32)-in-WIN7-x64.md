Static (to build the VST plugin) in QT 5.5.1:

This tutorial is based on the method described in this video:

https://www.youtube.com/watch?v=Oyb20BAgx0U .

 with some modifications related to the Jamtaba specific build.
***
**1.-** Download:

http://qt.mirror.constant.com/archive/qt/5.5/5.5.1/qt-opensource-windows-x86-mingw492-5.5.1.exe

https://www.python.org/ftp/python/3.4.3/python-3.4.3.amd64.msi

http://dl.bintray.com/oneclick/rubyinstaller/rubyinstaller-2.2.3-x64.exe

http://strawberryperl.com/download/5.22.0.1/strawberry-perl-5.22.0.1-64bit.msi

NOTE: For x86 look for the correct phyton, pearl and ruby releases.
***
**2.-** Install **QT** first complete with all options checked, then the rest of the above.
***
**3.-** Go to `C:\Qt\Qt5.5.1\5.5\Src\qtbase\mkspecs\win32-g++` and edit the **qmake.conf** file. Look for the line `QMAKE_LFLAGS = ` and add `-static -static-libgcc` .

 It should read something like this:

`QMAKE_LFLAGS = -static -static-libgcc` 

***
**4.-** Run the QT CMD in the start menu:

[[/images/QT_CMD.jpg|qt cmd]]

 and go back one directory using cd.. and then to the **src\qtbase directory** (type **cd src** and then **cd qtbase** to get there).

Type:

**set Path=C:\Qt\Qt5.5.1\Tools\mingw492_32\bin;C:\Windows\System32;C:\Windows;C:\Python34;C:\Ruby22-x64;C:\Strawberry\perl**

Be careful to set your own paths. The ones above may be different.

***
**5.-** Next type:

`configure -release -opensource -confirm-license -static -no-sql-psql -no-sql-mysql -no-sql-odbc -no-sql-tds -no-sql-oci -no-sql-db2 -no-sql-sqlite -no-sql-sqlite2 -no-sql-ibase -no-audio-backend -no-cups -no-nis -no-dbus -nomake examples -nomake tests -platform win32-g++`

 and wait until the process finishes....

***
**6.-** Next type `mingw32-make` and wait. It can take from 30 minutes to hours to finish!

***
**7.-** Run QT and go to the **tools-> Options menu**. In the QT versions tab, select Add and select the file **qmake.exe** from this directory `C:\Qt\Qt5.5.1\5.5\Src\qtbase\bin`

***
**8.-** Now go to the Kits tab and select ADD. Change the following settings:

a) Name : QT5.

b) Device : Local PC (default).

c) Compiler : Mingw 4.9.2 32bit.

d) Debugger : GNU gdb 7.8.

e) Qt version: Qt 5.5.1 (Src).

***
 An alternative way for compiling QT in Static can be found here : https://www.youtube.com/watch?v=chMNUzpN4pw . Be sure to use the correct flags posted above for building or else Qt will not compile.
***

* [[Back to Wiki|Home]]
