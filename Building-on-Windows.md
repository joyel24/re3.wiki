
### Quick Guide

The easiest way to compile and run `re3` is to first [install](https://visualstudio.microsoft.com/downloads/) Visual Studio 2015 or later in your machine. You need to make sure you also download the "Desktop development with C++" additional package as shown in the image below.

![](https://camo.githubusercontent.com/308942d639c760b45c5c8f4029473c66c7aadfc13735eb051a4aeb563975e4d6/68747470733a2f2f692e696d6775722e636f6d2f47466f795543652e706e67)  
Visual Studio Installer: C++ Tools

You'll need `git` installed in your computer to pull the code. You can get it [here](https://git-scm.com/download/win). Then open Command Prompt and change directory (`cd`) to a path where you would like to store the code like `C:\Windows`. Don't forget to include the **--recursive** parameter. Otherwise additional dependencies won't be downloaded and the code will not compile.

![](https://user-images.githubusercontent.com/78354625/158768369-33ce4ac8-c99f-4236-98e1-e19f54db6a88.png)

You should also use `setx` to define the directory where GTA is installed in your computer. Usually it's in `C:\Program Files (x86)\Steam\steamapps\common\Grand Theft Auto 3`. This is necessary to copy the `re3` executable into GTA 3 directory after each build.

![](https://camo.githubusercontent.com/2e019ff15bbdf93b7c95e8c94ba7c381ada4f002b9a2ee4ba8ee1efe6eb9405b/68747470733a2f2f692e696d6775722e636f6d2f50313268356b612e706e67)  

If the clone succeed then a folder called `re3` will be created. You can just `cd re3` or open with the File Explorer. You can click one of `premake-vs<X>.cmd` files to generate the VS solution files. In my case, as VS 2019 is installed, then it would be `premake-vs2019.cmd`.

![](https://camo.githubusercontent.com/440721aa86471ac23564f346e3c58b84e137ac5b16cb27b860bf6349e2c175f0/68747470733a2f2f692e696d6775722e636f6d2f7a767a437352562e706e67)  

A `build` folder will be created. Open it and click at `re3.sln` file to open the project.

![](https://camo.githubusercontent.com/d606efe30459904a91df6c46ada4b84f6e59401b4ba6336029fb7c28d525fb76/68747470733a2f2f692e696d6775722e636f6d2f48356874656a752e706e67)  

You should see a window that looks like this. Let's choose `win-x86-librw_d3d9-oal` configuration to get started. Either press `F7` key into your keyboard or go to `Build > Build Solution` menu entry.

![](https://camo.githubusercontent.com/ddb5447699de5de1dddb35fffc555d53cb4c75003e12ee7b2befc48f4a60bb8b/68747470733a2f2f692e696d6775722e636f6d2f3961794d584a4f2e706e67)  

Now you must copy some extra `DLL` files to your GTA installation directory. Copy both of `vendor/mpg123/dist/Win32/libmpg123-0.dll` and `vendor/openal-soft/dist/Win32/OpenAL32.dll` there like shown in the image below. Also note: your game directory should be as vanilla as possible. In other words, don't install any modifications (e.g. CLEO), otherwise the game may crash.

![](https://camo.githubusercontent.com/dd819c4ab07b24c44ff19a1991d646f91326a9014538bfd06643bad72e014d84/68747470733a2f2f692e696d6775722e636f6d2f68796c385554642e706e67)  

If you compile the "Debug" variant the executable will be only named `re3.exe`. The "Release" one will be `re3-release.exe`. Note that both `libmpg123-0.dll` and `OpenAL32.dll` are copied into the game folder.

### Premake Options

The basic syntax to generate the build files using [premake](https://premake.github.io/) is: `premake5 COMMAND [options...]`. The command can be any of `vs<X>` (e.g. `vs2019`). The options are listed below:

-   `with-librw`: compile using the [open source](https://github.com/aap/librw) RW implementation by aap. This will require the dependency to be present at `vendor/librw`
-   `with-asan`: build with [address sanitizer](https://en.wikipedia.org/wiki/AddressSanitizer)
-   `with-lto`: build with [link time optimization](https://en.wikipedia.org/wiki/Interprocedural_optimization#WPO_and_LTO)
-   `glfwdir64`: specify the path to GLFW 64-bit installation directory (where you unpacked the .zip file)
-   `glfwdir32`: specify the path to GLFW 32-bit installation directory
-   `no-git-hash`: disable generating the repository hash every build
-   `no-full-paths`: don't print [full paths](https://docs.microsoft.com/en-us/previous-versions/visualstudio/visual-studio-2010/027c4t2s(v=vs.100)) into binary (windows only)

If you want to compile with [GLFW](https://www.glfw.org/), then you must specify `--glfwdir<X>`. If you unpack the zip file into the `vendor` folder, then this won't be necessary.

You can also run `premake5 --help` to view a full list of options.
