Let's create a main menu for our game and use CRYMIUM to render and control it.

## Create the main menu
- In the root directory of your project find the `Assets/UIs` directory we created in tutorial 1.
- In `Assets/UIs` create another new folder called "MainMenu".
- In `Assets/UIs/MainMenu` create a HTML file called "index.html".
- Open `Assets/UIs/MainMenu/index.html` in a text editor and paste the following HTML into it:
```
<!DOCTYPE html>
<html style="height:100%;background:white">
<head>
<style>
.menu-item {
	background-color: #eee;
	flex:1;
	margin:50px;
	display: flex;
	justify-content: center;
	align-items: center;
	font-size: large;
}

.menu-item:focus {
  background-color: #ccc;
}
</style>
</head>
    <body style="height:100%;margin:0">
        <div style="height:100%;max-width:100%;display:flex;flex-direction:column">
		<div id="new-game" class="menu-item" tabindex=0 onclick="onNewGameSelected()">New Game</div>
		<div id="options" class="menu-item" tabindex=0>Options</div>
		<div id="quit" class="menu-item" tabindex=0>Quit</div>
	</div>
		
	<script>
		var selectedIndex = 0;
			
		var menuItems = document.getElementsByClassName("menu-item");
			
		var menuItemCount = menuItems.length;

		var focused = menuItems[0];

		document.getElementById(menuItems[selectedIndex].id).focus();
		
		function onKeyPress(e) {
			  
			if(event.key === 'ArrowDown') {

				if(selectedIndex >= menuItemCount - 1) {
					selectedIndex = 0;
				}
				else {
					selectedIndex++;
				}

				focused = document.getElementById(menuItems[selectedIndex].id);
				focused.focus();
						
			}
				
			if(event.key === 'ArrowUp') {

				if(selectedIndex <= 0) {
					selectedIndex = menuItemCount - 1;
				}
				else {
					selectedIndex--;
				}

				focused = document.getElementById(menuItems[selectedIndex].id);
				focused.focus();

			}

			if(event.key === 'Enter' && focused != null)
			{
				focused.click();
			}

		}

		function onNewGameSelected() {

			window.cefQuery({
				request: 'new-game',
				onSuccess: function(response) {},
				onFailure: function(error_code, error_message) {}
			});
		}
			
		document.addEventListener('keydown', onKeyPress);
	</script>
    </body>
</html>
```

The main menu has three menu items: New Game, Options and Quit.
It also has some JavaScript that allows us to cycle between the menu items by pressing up or down on the keyboard.

## Use the main menu in the CRYENGINE project

Let's update the game's code so that it opens our main menu when it starts.

- With `build/Game.sln` open in Visual Studio, in the Solution Explorer find `Project/Game/GamePlugin.cpp`.
- Open `Project/Game/GamePlugin.cpp` and find the code we added in tutorial 1 to render the simple UI:
```
//gEnv->pConsole->ExecuteString("map example s", false, true);
_crymiumContainer = CrymiumContainerComposer::Compose();
_crymiumContainer->GetCrymiumInitialiser()->Initialise();
_crymiumContainer->GetUiActivator()->Activate("SimpleUI");
```
- Update the code so that we open the main menu instead of the simple UI:
```
//gEnv->pConsole->ExecuteString("map example s", false, true);
_crymiumContainer = CrymiumContainerComposer::Compose();
_crymiumContainer->GetCrymiumInitialiser()->Initialise();
_crymiumContainer->GetUiActivator()->Activate("MainMenu");
```
- Rebuild the solution.

Now when you run the game you should see the main menu we just added. When you press up and down on your keyboard CRYMIUM will send the inputs to the menu and cycle between the options.

## Implement the New Game menu item

So far we can cycle through the menu items, but we can't actually select any of them.
Let's wire up the New Game menu item so that we can press enter on the keyboard to select it and load the game map.

The main menu sends a request to CEF when selected, using `window.cefQuery`:

```
function onNewGameSelected() {

	window.cefQuery({
		request: 'new-game',
		onSuccess: function(response) {},
		onFailure: function(error_code, error_message) {}
	});
}
```

We need to update our game code so that CRYMIUM will open the map when it receives this request. We can do this by creating an implementation of CRYMIUM's `ICefMessageHandler` and registering it for use.

- With the project solution still open in Visual Studio, in the Solution Explorer find `Project/Game/GamePlugin.h`.
- Open `Project/Game/GamePlugin.h` and add the following class at the bottom of the file, after the closing bracket of the `CGamePlugin` class:
```
class NewGameMessageHandler : public ICefMessageHandler
{
public:
	NewGameMessageHandler(IUiCloser* uiCloser): _uiCloser(uiCloser) {}

	void Handle(std::string request)
	{
		if(request == "new-game")
		{
			gEnv->pConsole->ExecuteString("map example s", false, true);
			_uiCloser->Close();
		}
	}

private:
	IUiCloser* _uiCloser;
};
```

We now have a new `NewGameMessageHandler` class in our code that implements CRYMIUM's `ICefMessageHandler` interface.
`NewGameMessageHandler`'s `Handle` method is implemented to open the game map when the "new-game" request is received. It does this by using the line of code we commented out earlier.
It also uses CRYMIUM's `IUiCloser` to close the main menu. `IUiCloser` must be injected into the class via its constructor.

Now let's create an instance of `NewGameMessageHandler` and register it for use.

- In `Project/Game/GamePlugin.h` add an `ICefMessageHandler` field to the private section of `CGamePlugin`:
```
private:
	std::unique_ptr<ICrymiumContainer> _crymiumContainer;
	std::unique_ptr<ICefMessageHandler> _newGameMessageHandler;
};
```
- In `Project/Game/GamePlugin.cpp`, after we compose the CRYMIUM container but before we initialise CRYMIUM, assign an instance of `NewGameMessageHandler` to the new field, providing it in the `IUiCloser` instance from the CRYMIUM container, and then pass it to the container:
```
_crymiumContainer = CrymiumContainerComposer::Compose();

_newGameMessageHandler = std::make_unique<NewGameMessageHandler>(_crymiumContainer->GetUiCloser());
_crymiumContainer->Set(_newGameMessageHandler.get());

_crymiumContainer->GetCrymiumInitialiser()->Initialise();
_crymiumContainer->GetUiActivator()->Activate("MainMenu");
```
- Rebuild the solution.

Now when you run the game you can select the "New Game" menu item on the main menu to open the game map!