## Custom ECS setup

### Dirt Mode 

the following DirtSystems are to be added in order to start an ECS :
```csharp
AddSystem<ContentSystem>(); // should be inherited from for more controls over folder
AddSystem<SimulationSystem>(); 
```

A simple view to actor system can also be added but require extra service dependencies.
```csharp
AddSystem<PrefabService>();
AddSystem<CustomViewDispatcher>(); // must be inherited from (see below)
```

### Game Content

The ECS has a content dependency to provide actor creation through data.
The file is an `AssemblyCollection` and has to be named `assemblies.client` within the content map. 


### View Dispatcher

A custom view dispatcher has to be created and inherit from existing class for binding your own game views to the ECS

* for offline games the class may inherit from `SimulationViewDispatcher`
* for online games the class may inherit from `MultiplayerViewDispatcher`

and lastly the class needs to listen for actor events in order to work properly.


```csharp
    public class CustomViewDispatcher : MultiplayerViewDispatcher, IContentSystem, IEventReader
    {
        [BaseContent("gameviews")]
        private ViewDatabase m_GameViews = default;
        protected override ViewDefinition[] ViewDefinitions => m_GameViews.Definitions;

        public override void Initialize(DirtMode mode)
        {
            base.Initialize(mode);
            mode.FindSystem<SimulationSystem>().RegisterEventReader(this);
        }

        [SimulationListener(typeof(ActorEvent), ActorEvent.Created)]
        private void OnActorCreated(ActorEvent actorEvt)
        {
            base.AddActor(actorEvt.Actor);
        }
        [SimulationListener(typeof(ActorEvent), ActorEvent.Removed)]
        private void OnActorRemoved(ActorEvent actorEvt)
        {
            base.RemoveActor(actorEvt.Actor);
        }
    }
```

### Prefab service & View Definitions

_See Prefab Service_

When an actor is created, the system will look for a view that matches the actor composition. The system is pretty rough at the moment and will be reworked when the prefab charge exceeds the loading speed.

View prefabs must be referenced within the Prefab service asset file in order to be instantiated at runtime.

```csharp
// taken from ViewDefinition.cs
namespace Dirt.Model
{
    [System.Serializable]
    public class ViewDefinition
    {
        public enum ViewDisplay // Multiplayer Only
        {
            Everyone,    // prefab is the same for every players
            Others,      // validate if the actor isnt owned by the local player
            Local        // validate if the actor is owned by the local player
        }

        public enum ViewLoader
        {
            Fixed,        // The prefab name is static 
            Generic       // The prefab name is driven by a component information
        };

        public string Prefab; // Prefab name (only if ViewLoader.Fixed)
        public string[] Components; // Required components on the actor to validate this view
        public ViewLoader Loader;   // Loading method
        public ViewDisplay Display;  // Multiplayer only: 

        // ViewLoader.Generic 
        public string Prefix; // prefab prefix
        public string Component; // actor component that will be accessed
        public string Field;  // field to read the value from
    }
}
```

### Multiplayer Setup

The following systems are required to allow simulation sync with a remote server.

```csharp
AddSystem<MudConnector>(); // currently must be loaded after the simulation system
AddSystem<NetworkEventDispatcher>();
AddSystem<SimulationMessageSystem>();
```

Also make sure the view dispatcher inherit from `MultiplayerViewDispatcher`

Having properly set your simulation both server side and client side. A player will be sent to an initial simulation upon connecting and can be moved to other simulations

using GameInstance.MovePlayerToSimulation(player, simulation)
