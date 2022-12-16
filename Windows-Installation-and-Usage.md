# Installing rpggenerator on Windows
The only dependency that this code requires is the MinGW program to compile the necessary files.

## Installing MinGW
You can download [MinGW here.](https://sourceforge.net/projects/mingw/)

Once the file is downloaded, run the installer. I would suggest not adding a start menu entry or desktop icon,  
but if you wish to do so go for it. However, I suggest making sure that you install the graphical interface for  
the installer, as it is what I've used.

We need to install the mingw32-base and mingw32-gcc-c++ packages. To flag a package for installation, left-click  
on the specified package and select `Mark for Installation` from the dropdown menu. Once you have both packages  
selected it should like the screenshot below.  
![Image of flagged items](https://github.com/builderdev212/rpggenerator/blob/main/wiki_images/chosen_section.png)  
To install the selected items, select the installation dropdown menu at the top of the screen and choose the  
`Apply Changes` option.  

Finally, you must add MinGW to your windows environment paths. To do so, open up command prompt as administrator  
and enter the following command: `set PATH=C:\mingw\bin;%PATH%`

## Setting up rpggenerator

To set rpggenerator up, open up a command prompt. You can either manually download the repository or run  
`git clone https://github.com/builderdev212/rpggenerator` Navigate inside to the directory that contains the   
`gen.cpp` file. Run `g++ gen.cpp -o gen.exe` to create the executable. To run the program, execute `gen.exe`  
in the command prompt.
