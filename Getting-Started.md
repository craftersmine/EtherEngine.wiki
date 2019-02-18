# Getting started

### Step 1 - Download latest EtherEngine version
Firstly you need to get latest version of EtherEngine, you can get it at [Releases](https://github.com/craftersmine/EtherEngine/releases) page

### Step 2 - Extract engine into new folder
Engine is consists of small parts, some of that parts can be ignored and not be imported into your future project, but most of they must be near core library (for now all of the libraries needs to be near core). Archive contains all of engine libraries and apps, (and even GDK, which is not ready now, even for simple editings), folders which named as *.Renderer.Tester and *.GDK is standalone applications, and it can be used to grab all libraries from one folder

Libraries descriptions:
* Core - Main engine library, the heart of engine
* Renderer - Library that contains classes to help `Core` handle rendering, and also contains wrapper to GLGDI and OpenTK libraries
* Content - Content management library, in first moment can be seen that library doesn't required by engine, but thats not right, rendering engine uses `Texture` type from that library, and makes it required by engine
* Utilities - Utilitary engine classes and methods like `Logger`, `Debugging` etc, `Core` links to all of that classes, which makes it also required by engine.
* Input - Input handling helpers, it helps to use Keyboard, Gamepad, Mouse input to control your game. That library is not used straight by engine, and if you haven't any other input handling libraries, you will unable to process input and control game

### Step 3 - Create an Windows Forms project
Just create a new Windows Forms application project which contains all needed libraries for engine, delete standart template form and remove `Application.Run(new Form1())` line from `Program.cs`, it is going to be replaced by engine alternative

### Step 4 - Reference all libraries to your project
Go to Solution Explorer (or your IDE alternative) and Right Click on References, select Add reference and select libraries, if you have Visual Studio also Right Click on References, select Add reference, in left menu select Browse, click on Browse button on the bottom of the window, select libraries, and press Open

That's it, engine has linked to your project and you ready to write a game