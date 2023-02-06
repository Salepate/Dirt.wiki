# Network Events

## Sending Events

### Shared (Server/Client)

Inherit from Dirt.Network.NetworkEvent

```csharp
// MyEvent.cs
using Dirt.Network;
public class MyEvent : NetworkEvent
{
  public int EventValue;
}

```

### Plugin (Server)

```csharp
// send event using PlayerManager
PlayerManager playerMgr = game.Get<PlayerManager>();
// Sending to all players
playerMgr.SendEvent(new MyEvent() { EventValue = 1 });
// Send to a stream group
StreamGroup streamGroup =  ... // obtained through SimulationManager
playerMgr.SendEventTo(new MyEvent() { EventValue = 1 }, streamGroup);
// Send to a specific player
GamePlayer player = ... // obtained through PlayerManager
playerMgr.SendEventTo(new MyEvent() { EventValue = 0}, player );
```

### Unity (Client)
```csharp
// Add NetworkEventDispatcher system as a service
public class MMOOnlineServices : DirtMode
{
    public override bool IsService => true;
    public override void OnInitialize()
    {
        AddSystem<NetworkEventDispatcher>();
    }

    public override void OnModeReady()
    {
        DirtStarter.LoadMode<AuthMode>();
    }
}

// listen to your specific event in any other DirtSystem
public class EventListener : DirtSystem
{
    public override void Initialize(DirtMode mode)
    {
        base.Initialize(mode);
        var netDispatcher = mode.FindSystem<NetworkEventDispatcher>();
        netDispatcher.Listen<MyEvent>(OnCustomEvent);
    }
    private void OnCustomEvent(MyEvent evt)
    {
        Console.Message("Event value: " + evt.EventValue);
    }
}
```
