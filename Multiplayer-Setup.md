## Headless Server

1. Create a console project
1. Add nuget package Dirt.ServerApplication
1. Configure the App.config
1. Add and configure the following keys
```xml
    <appSettings>
        <add key="ServerPort" value="{SERVER_PORT}" />
        <add key="MaxClient" value="{MAX_CLIENT}" />
        <add key="PluginFile" value="{PLUGIN_NAME}" />
        <add key="PluginClass" value="{PLUGIN_CLASS}" />
        <add key="ContentRoot" value="{CONTENT_PATH}" />
        <add key="ContentVersion" value="{CONTENT_MAP_NAME}" />
        <add key="WebServerPort" value="{WEB_SERVICE_PORT}" />
        <add key="TickRate" value="{UPDATE_RATE}" />
    </appSettings>
```
1. Use Dirt.ServerApplication.ServerApp class
```csharp
using Dirt.ServerApplication;

namespace Magic.GameServer
{
    public class Program
    {
        static void Main(string[] args)
        {
            ServerApp app = new ServerApp();
            app.Run();
        }
    }
}
```

## Unity Client

1. Import Dirt.Unity.Network, Dirt.Network, NetSerializer, Mud within unity project (can be found altogether by building Dirt.Unity.Network project)
1. Use `MudConnector` system to connect to server
1. Call `MudConnector.StartSocket(ip, port, playerName)` to connect*

\* _the player name is now obsolete_

