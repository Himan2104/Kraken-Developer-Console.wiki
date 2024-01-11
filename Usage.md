## Setting up the Developer Console
- The console object is a DDOL that can only be created in your "Splash" or "Init" scene. This is a scene that loads when the game starts and has the build index of 0. This scene should only be loaded once. Too many restrictions, I know, maybe I'll change this in the future but all of my games generally follow this pattern to load stuff that exists for the entire lifetime of the application.
- You can create the developer console object by navigating to Kraken > Developer Console in the main toolbar. You can choose between 2 UI frameworks, i.e., UGUI and IMGUI (recommended).

![image](https://github.com/Himan2104/Kraken-Developer-Console/assets/30323968/a6672b4c-7b5e-4449-bb55-e88992ddebfd)

- Enable the Generate Log File option to dump all logs to a file. This cannot be changed at runtime and must be set before building the application.
- When the object is created, you can click on it and check its inspector to edit the colors for different types of logs.
![image](https://github.com/Himan2104/Kraken-Developer-Console/assets/30323968/8f277704-31c9-456c-8909-f57afd33f120)

## Console Variables
### Registering a console variable
You can register a console variable by simply calling the `RegisterCvar` function of the `DeveloperConsoleAPI` class. It takes name of the variable as argument 1 and value as argument 2
```cs
DeveloperConsoleAPI.RegisterCVar<float>("ballSpeed", 1.0f);
DeveloperConsoleAPI.RegisterCVar<string>("ballColor", "FF000000");
```
**NOTE**: Sadly, there is no way to make these value persist between sessions, but I am working on it.

---

### Getting the cvar and listening to changes
You can easily get the registered cvar and listen to changes to its value and bind actions to it.
```cs
//retrieving the ball color and speed cvars
ConsoleVariable<float> ballSpeed = DeveloperConsoleAPI.GetCVar<float>("ballSpeed");
ConsoleVariable<string> ballColor = DeveloperConsoleAPI.GetCVar<string>("ballColor");

//adding a listener to on value changed to modify all balls in the scene
ballSpeed.OnValueChanged.AddListener(UpdateAllBallSpeeds);
ballColor.OnValueChanged.AddListener(UpdateAllBallColors);
```
---

### Modifying cvars using the console
To change the value of your cvar open the console, type in the name of the cvar and the new value. It's that easy!
![image](https://github.com/Himan2104/Kraken-Developer-Console/assets/30323968/0a5172c0-7e24-4587-834b-e2d2ba8b54c4)



## Console Commands
### Creating and registering commands
Unlike cvars, commands don't hold values (although they can!) but perform certain actions. This can range from loading a level to activating cheats for testing you game. You can create and register a command as follows:
- Create a class that inherits from `IConsoleCommand`.
- Override its `ProcessCommand(string[] args)` function and add your functionality to it. You can also create local variables to store some values.
```cs
public class SetFOV: IConsoleCommand
{
    private int min_fov = 60;
    private int max_fov = 120;

    public ConsoleOutput ProcessCommand(string[] args)
    {
        int input_fov = int.Parse(args[0]);

        input_fov = Mathf.Clamp(input_fov, min_fov, max_fov);

        var cams = GameObject.FindObjectsOfType<Camera>();

        foreach(Camera cam in cams)
        {
            cam.fieldOfView = input_fov;
        }

        return new ConsoleOutput(ConsoleOutput.Type.INF, "FOV = " + input_fov.ToString());
    }
}
```
- In one of your monobehavior classes, call the `RegisterCommand` function to register it.
```cs
public class MyComponent: MonoBehaviour
{
    void Start()
    {
        DeveloperConsoleAPI.RegisterCommand<SetFOV>("SetFOV");
    }
```
Alternatively, you can create a class that registers all you commands in a single go. It's all up to you!

---

### Using commands
Simply call the command in the console and provide it with all the necessary arguments.
![image](https://github.com/Himan2104/Kraken-Developer-Console/assets/30323968/4f2b95df-c6e9-4933-9859-e59f556900a6)

