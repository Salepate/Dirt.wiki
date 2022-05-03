# Dirt.Unity

## Game Mode and systems

### Bootstrap
_note: dirt systems are not part of the Simulation framework_

The main goal is to have complete control over game objects update logic, scene management and resources management.
The framework makes use of a bootstrap scene with a single Monobehaviour : `DirtStarter`.

Its interface automatically detects your existing game modes to let you select the initial flow.

### Dirt Mode

To declare a new game mode, simply inherit from `Dirt.DirtMode`. Its only purpose is to add systems that will run the game logic.
```csharp
using Dirt;

public class ExplorationMode : DirtMode
{
    public override Initialize()
    {
      AddSystem<World>();
      AddSystem<MobSpawner>();
      AddSystem<ExplorationController>();
      AddSystem<InitializationFlow>();
    }
}
```

_Loading is synchronous._

### Dirt System

A system is a rule that operates as long as the mode is running. Unless the mode is marked as being a service mode, the system will be unloaded upon changing mode.

The IContentSystem interface allow a system to load resources assets before initialization (see `BaseContentAttribute`)

### Provided Services and Systems
Dirt comes in with a few handy services or systems that you can directly use or inherit :
* `ContentSystem` read data from json and binaries that are not managed by unity (also used by the Simulation)
* `GameObjectService` global pool for game objects that work using prefab references (no string)
* `PrefabService` global prefab map that let user access prefab by name
* `SimulationSystem` ECS
* `SimulationViewDispatcher` ECS Actor View binding. 

## Code Documentation
Coming soon