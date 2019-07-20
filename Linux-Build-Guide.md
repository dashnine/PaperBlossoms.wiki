While we don't currently provide official builds of Paper Blossoms on Linux, the application is completely cross platform, and should build and run just fine on most linux distributions.  The following steps are a brief guide to building the application (in this case, on Ubuntu).

# Installing Qt
To get Qt, we recommend using the official download from [https://www.qt.io/download](https://www.qt.io/download).  It is possible to install Qt (5.9 or greater, with webengine!) from your distro's package repository, but your mileage may vary!
As of the date of writing: scroll down and choose 'Go Open Source'
It will recommend the linux download. Scroll down and click 'Download'
Save File
In a terminal, navigate to the downloads folder, and make the download executable:

`chmod +x qt-unified-linux-x64-XXXXXXXX.run`

Then run the file:
`./qt-unified-linux-x64-XXXXXXXX.run`

Click Next. 

You can then click 'Skip' to avoid logging in with a Qt account, if desired.

Click next until presented with a list of versions.  To be safe, you can click the checkbox next to the latest Qt (at this time, 5.13.0).  At the minimum, this should include Desktop gcc 64-bit and Qt WebEngine.  Click Next to install Qt.

## # Additional Dependency: GCC
Recent versions of Qt creator include a clang compiler, but this may not build Paper Blosssoms successfully.  Run the following to get C++ compilers:

`sudo apt-get install build-essential libgl1-mesa-dev`


# Getting the Paper Bossoms source
1) Install git.  On most debian-like systems (i.e. Ubuntu) you can run the following in a terminal:
`sudo apt install git`

2) Clone the repository:
`git clone https://github.com/dashnine/PaperBlossoms.git`

# Setting Up the Environment
1. Launch Qt Creator, and choose File->Open File or Project....  
2. Navigate to the cloned source and Choose PaperBlossomsSolution.
3. If Qt is properly installed, you should see the version you downloaded on a Configure Project screen.  Example: Desktop Qt 5.13.0 GCC 64 bit . 

## Troubleshooting note: 
Ideally QtCreator will automatically detect GCC, but this may not occur--in this case, you may have to adjust the kit to reference GCC.  You can do so under Tools->Options->Kits. 
Select the kit and scroll to Compiler.
This should read 
* **C:   GCC (C, x86, 64bit in /usr/bin)**
* **C++: GCC (C++, x86, 64bit in /usr/bin)**

If this is not so, set them accordingly. If these are not present, ensure you installed build-essential and libgl1-mesa-dev as instructed above.

Click Configure Project to finish if the kit looks correct.

# Building
After a few moments, the project will load.  To build it, click the green arrow in the lower-left corner, underneath the word 'Debug'.  This will run qmake and generate and run the build.

# Running Regularly
Because the libraries are installed on your system, you should be able to run the now-built app directly from the command line; it will be located in a folder alongside your cloned source repo, build-PaperBlossomsSolution-XXXXXXXX-Debug/PaperBlossoms.  Inside that file is a PaperBlossoms file you can run directly:
`./PaperBlossoms`