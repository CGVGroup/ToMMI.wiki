## Token Engine
Fundamental element of the framework is the **TokenEngine** component. It can be attached to any GameObject in the scene or it can be found as a prefab in *"ToMMI/Prefabs"*. ToMMI allows to access token and multi-touch information either through an event based system or by cycling token and touch collections.

## Token Events
It is possible to receive token events (**Placed**, **Updated** and **Removed**) from the token engine either through explicit subscription in any MonoBehaviour script or through the **ApplicationToken** component.

### Explicit Subscription
Explicitly subscribing to the Token Engine events will redirect all events to the subscriber. Upon handling the event it is possible to check if the Class or ID is the desired one.

Subscription can be performed either in the **Start()** or **Awake()** function

```c#
TokenManager tm = TokenManager.Instance;
if (tm != null)
{
	tm.TokenPlacedOnScreen += Tm_TokenPlacedOnScreen;
	tm.ScreenTokenUpdated += Tm_ScreenTokenUpdated;
	tm.TokenRemovedFromScreen += Tm_TokenRemovedFromScreen;
}
```

And then handle the events:

```c#
private void Tm_TokenRemovedFromScreen(object sender, ApplicationTokenEventArgs e)
{
	Token token = e.Token;
}

private void Tm_ScreenTokenUpdated(object sender, ApplicationTokenEventArgs e)
{
	Token token = e.Token;
}

private void Tm_TokenPlacedOnScreen(object sender, ApplicationTokenEventArgs e)
{
	Token token = e.Token;
}
```
An example script can be found in *"Assets/ToMMI/Scripts/TokenEventsSubscriber.cs"* along with the scene *"Assets/ToMMI/Examples/Token Events Subscriber"*.

## Cycle Token Data
Token data as well as finger input data is accessible in the **Tokens** and **Touches** collections exposed in the **InputManager** class. Cycling through the lists can be performed in an **Update()** callback of any MonoBehaviour component.

```c#
public void Update ()
{
	//Cycle through Token Data
	foreach (Token t in InputManager.Tokens)
	{
		//Perform operations with Token Data
		int tokenId = t.Id;
		Vector2 tokenPosition = t.Position;
		float tokenAngle = t.Angle;
	}

	foreach(FingerTouch finger in InputManager.Touches)
	{
		//Perform operations with finger touch data
		TouchState fingerState = finger.State;
		Vector2 fingerPosition = finger.Position;
	}
	
}
```
An example script can be found in "Assets/ToMMI/Scripts/TokenDataCycle.cs" along with the scene "Assets/ToMMI/Examples/Token Data Cycle".  

### Application Token
It's job is to redirect any event of a specific token class to a MonoBehaviour script which implements the **ITokenEvents** interface. Attach the **ApplicationToken** component to any GameObject in the scene, in the **TokenClass** field set the desired token class which events you wish to register to, in the target field place a reference to any GameObject containing a Mono script implementing the ITokenEvents interface.

```csharp
public class BasicToken : MonoBehaviour, ITokenEvents 
{


    //All token Events Are redirected Here

    public void OnTokenPlacedOnScreen(object sender, ApplicationTokenEventArgs e)
    {
        
    }

    public void OnTokenRemovedFromScreen(object sender, ApplicationTokenEventArgs e)
    {
        
    }

    public void OnTokenUpdated(object sender, ApplicationTokenEventArgs e)
    {
        
    }
}
``` 