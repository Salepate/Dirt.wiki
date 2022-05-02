# Setup a Dirt Project

## External Project setup

_If you want to keep your project loosely coupled with Unity you can follow these steps._

1. Set the Dirt.git\nuget folder as a source for visual studio
1. Create your class library project (I use .net framework 4.6)
1. Install the desired packages (Game, Common, Simulation, Network...)
1. For each class library you should ensure to have its binaries exported in a shared folder
    (i.e.: add post build event `xcopy $(TargetPath) $(SolutionDir)..\Libraries\ /Y`)
1. A content folder will be needed, you can copy the Content available on this repo to start with a base

## Unity Project creation

1. Create project with Unity HUB
1. Create a folder to import Dirt collection (Externals/Dirt/Plugins)
1. Import Dirt collection (Dirt.Game, Dirt.Simulation, Dirt.log, Dirt.Unity, Dirt.Unity..Logger) within the created folder
1. Import Newtonsoft
1. Import Editor.Coroutine package from Unity
1. Import Dirt.Unity.Editor
1. Configure Dirt Project Information (Project Settings/Dirt)
1. the csc.rsp should be installed at the top most directory (Assets/) if asmdef are not used.

### Setup Project Watcher (for external projects)
Helps auto import dll when updated

1. Configure Project Settings > Dirt > Watcher
1. Make sure to enable it


## Import Utilities (optional)

GameContent.exe - Create a json map based on an input directory
> usage: `# GameContent.exe <inputdir> <output>`