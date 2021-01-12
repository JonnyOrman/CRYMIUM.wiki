Let's create an in game HUD and use CRYMIUM to render and update it.

# Create a HUD

- In the root directory of your project find the `Assets/UIs` folder we created in [Tutorial 1](https://github.com/JonnyOrman/CRYMIUM/wiki/Tutorial-1:-Rendering-a-UI).
- In `Assets/UIs`, create another new folder called "HUD".
- In `Assets/UIs/HUD`, create a HTML file called "index.html".
- Open `Assets/UIs/HUD/index.html` in a text editor and paste the following HTML into it:
```
<!DOCTYPE html>
<html style="height:100%">
    <body style="height:100%;margin:0">
        <div style="height:100%;display:flex;flex-direction:column">
            <div style="flex:7"></div>
            <div style="flex:1;display:flex">
                <div style="flex:1;display:flex">
                    <div style="flex:3;display:flex;padding:20px">
                        <div id="ammo-meter-available" style="height:100%;background-color:green"></div>
                        <div id="ammo-meter-used" style="height:100%;background-color:red"></div>
                    </div>
                    <div id="ammo-counter" style="flex:1;display:flex;justify-content:center;align-items:center;font-size:xx-large"></div>
                </div>
                <div style="flex:2"></div>
            </div>
        </div>
        <script>
            var maxAmmo = 0;
            var availableAmmo = 0;
            var usedAmmo = 0;

            var ammoMeterAvailableElement = document.getElementById("ammo-meter-available");
            var ammoMeterUsedElement = document.getElementById("ammo-meter-used");
            var ammoCounterElement = document.getElementById("ammo-counter");
            
            function setMaxAmmo(newMaxAmmo) {
                maxAmmo = newMaxAmmo;
            }

            function updateAmmo(newAvailableAmmo) {
                usedAmmo = maxAmmo - newAvailableAmmo;
                availableAmmo = newAvailableAmmo;

                ammoMeterAvailableElement.style.flex = availableAmmo;
                ammoMeterUsedElement.style.flex = usedAmmo;

                ammoCounterElement.innerHTML = availableAmmo + '/' + maxAmmo;
            }
	</script>
    </body>
</html>
```
The HUD has a meter and a counter displaying how much ammo the player has left.
It has the JavaScript functions `setMaxAmmo` and `updateAmmo`, which can be used to set this data.
We want the meter and counter to update as the player fires, showing how much ammo the player has left.

# Add an ammo limit and reload timer

Currently, the player can fire as many shots as they want and never run out of ammo.
Before we do anything with CRYMIUM, let's update the game code so that there is an ammo limit, and when the player runs out they have to wait for a reload timer to finish before they get more.

## Add the new fields

- With the project solution open in Visual Studio, in the Solution Explorer find `Project/Game/Components/Player.h`.
- Open `Project/Game/Components/Player.h`, and find the protected section at the bottom of the `CPlayerComponent` class:
```
protected:
	bool m_isAlive = false;

	Cry::DefaultComponents::CCameraComponent* m_pCameraComponent = nullptr;
	Cry::DefaultComponents::CCharacterControllerComponent* m_pCharacterController = nullptr;
	Cry::DefaultComponents::CAdvancedAnimationComponent* m_pAnimationComponent = nullptr;
	Cry::DefaultComponents::CInputComponent* m_pInputComponent = nullptr;
	Cry::Audio::DefaultComponents::CListenerComponent* m_pAudioListenerComponent = nullptr;

	FragmentID m_idleFragmentId;
	FragmentID m_walkFragmentId;
	TagID m_rotateTagId;

	CEnumFlags<EInputFlag> m_inputFlags;
	Vec2 m_mouseDeltaRotation;
	MovingAverage<Vec2, 10> m_mouseDeltaSmoothingFilter;

	FragmentID m_activeFragmentId;

	Quat m_lookOrientation; //!< Should translate to head orientation in the future
	float m_horizontalAngularVelocity;
	MovingAverage<float, 10> m_averagedHorizontalAngularVelocity;
};
```
- After the protected section, add a private section with the fields needed for the ammo limit and reload functionality:
```
protected:
	bool m_isAlive = false;

	Cry::DefaultComponents::CCameraComponent* m_pCameraComponent = nullptr;
	Cry::DefaultComponents::CCharacterControllerComponent* m_pCharacterController = nullptr;
	Cry::DefaultComponents::CAdvancedAnimationComponent* m_pAnimationComponent = nullptr;
	Cry::DefaultComponents::CInputComponent* m_pInputComponent = nullptr;
	Cry::Audio::DefaultComponents::CListenerComponent* m_pAudioListenerComponent = nullptr;

	FragmentID m_idleFragmentId;
	FragmentID m_walkFragmentId;
	TagID m_rotateTagId;

	CEnumFlags<EInputFlag> m_inputFlags;
	Vec2 m_mouseDeltaRotation;
	MovingAverage<Vec2, 10> m_mouseDeltaSmoothingFilter;

	FragmentID m_activeFragmentId;

	Quat m_lookOrientation; //!< Should translate to head orientation in the future
	float m_horizontalAngularVelocity;
	MovingAverage<float, 10> m_averagedHorizontalAngularVelocity;

private:
	int _maxAmmo;
	int _availableAmmo;
	bool _isReloading;
	float _reloadDurationSeconds;
	float _lastReloadStartTimeSeconds;
};
```

In our player class we have added the following fields:
- A `_maxAmmo` field to set the max ammo to hold at a time.
- An `_availableAmmo` field to store the current amount of ammo available to the player.
- An `_isReloading` field to track when the player is currently reloading.
- A `_reloadDurationSeconds` field to set the reload duration.
- A `_lastReloadStartTimeSeconds` field to track when the last reload started.

We can now use these fields to build the ammo limit and reload functionality.

## Implement the ammo limit and reload timer

First, let's set the initial values of each of these fields.

- In the Solution Explorer, find `Project/Game/Components/Player.cpp`.
- Open `Project/Game/Components/Player.cpp` and find the implementation of `void CPlayerComponent::Initialize()`, which should look like this:
```
void CPlayerComponent::Initialize()
{
	// The character controller is responsible for maintaining player physics
	m_pCharacterController = m_pEntity->GetOrCreateComponent<Cry::DefaultComponents::CCharacterControllerComponent>();
	// Offset the default character controller up by one unit
	m_pCharacterController->SetTransformMatrix(Matrix34::Create(Vec3(1.f), IDENTITY, Vec3(0, 0, 1.f)));

	// Create the advanced animation component, responsible for updating Mannequin and animating the player
	m_pAnimationComponent = m_pEntity->GetOrCreateComponent<Cry::DefaultComponents::CAdvancedAnimationComponent>();
	
	// Set the player geometry, this also triggers physics proxy creation
	m_pAnimationComponent->SetMannequinAnimationDatabaseFile("Animations/Mannequin/ADB/FirstPerson.adb");
	m_pAnimationComponent->SetCharacterFile("Objects/Characters/SampleCharacter/thirdperson.cdf");

	m_pAnimationComponent->SetControllerDefinitionFile("Animations/Mannequin/ADB/FirstPersonControllerDefinition.xml");
	m_pAnimationComponent->SetDefaultScopeContextName("FirstPersonCharacter");
	// Queue the idle fragment to start playing immediately on next update
	m_pAnimationComponent->SetDefaultFragmentName("Idle");

	// Disable movement coming from the animation (root joint offset), we control this entirely via physics
	m_pAnimationComponent->SetAnimationDrivenMotion(true);

	// Load the character and Mannequin data from file
	m_pAnimationComponent->LoadFromDisk();

	// Acquire fragment and tag identifiers to avoid doing so each update
	m_idleFragmentId = m_pAnimationComponent->GetFragmentId("Idle");
	m_walkFragmentId = m_pAnimationComponent->GetFragmentId("Walk");
	m_rotateTagId = m_pAnimationComponent->GetTagId("Rotate");

	// Mark the entity to be replicated over the network
	m_pEntity->GetNetEntity()->BindToNetwork();
	
	// Register the RemoteReviveOnClient function as a Remote Method Invocation (RMI) that can be executed by the server on clients
	SRmi<RMI_WRAP(&CPlayerComponent::RemoteReviveOnClient)>::Register(this, eRAT_NoAttach, false, eNRT_ReliableOrdered);
}
```
- At the end of the method, set the initial values of the new fields:
```
void CPlayerComponent::Initialize()
{
	// The character controller is responsible for maintaining player physics
	m_pCharacterController = m_pEntity->GetOrCreateComponent<Cry::DefaultComponents::CCharacterControllerComponent>();
	// Offset the default character controller up by one unit
	m_pCharacterController->SetTransformMatrix(Matrix34::Create(Vec3(1.f), IDENTITY, Vec3(0, 0, 1.f)));

	// Create the advanced animation component, responsible for updating Mannequin and animating the player
	m_pAnimationComponent = m_pEntity->GetOrCreateComponent<Cry::DefaultComponents::CAdvancedAnimationComponent>();
	
	// Set the player geometry, this also triggers physics proxy creation
	m_pAnimationComponent->SetMannequinAnimationDatabaseFile("Animations/Mannequin/ADB/FirstPerson.adb");
	m_pAnimationComponent->SetCharacterFile("Objects/Characters/SampleCharacter/thirdperson.cdf");

	m_pAnimationComponent->SetControllerDefinitionFile("Animations/Mannequin/ADB/FirstPersonControllerDefinition.xml");
	m_pAnimationComponent->SetDefaultScopeContextName("FirstPersonCharacter");
	// Queue the idle fragment to start playing immediately on next update
	m_pAnimationComponent->SetDefaultFragmentName("Idle");

	// Disable movement coming from the animation (root joint offset), we control this entirely via physics
	m_pAnimationComponent->SetAnimationDrivenMotion(true);

	// Load the character and Mannequin data from file
	m_pAnimationComponent->LoadFromDisk();

	// Acquire fragment and tag identifiers to avoid doing so each update
	m_idleFragmentId = m_pAnimationComponent->GetFragmentId("Idle");
	m_walkFragmentId = m_pAnimationComponent->GetFragmentId("Walk");
	m_rotateTagId = m_pAnimationComponent->GetTagId("Rotate");

	// Mark the entity to be replicated over the network
	m_pEntity->GetNetEntity()->BindToNetwork();
	
	// Register the RemoteReviveOnClient function as a Remote Method Invocation (RMI) that can be executed by the server on clients
	SRmi<RMI_WRAP(&CPlayerComponent::RemoteReviveOnClient)>::Register(this, eRAT_NoAttach, false, eNRT_ReliableOrdered);

	_maxAmmo = 10;
	_availableAmmo = _maxAmmo;
	_isReloading = false;
	_reloadDurationSeconds = 2.f;
	_lastReloadStartTimeSeconds = 0.f;
}
```

This sets the player's max ammo to 10, and reload time to 2 seconds.
Now, let's update the logic to use these fields.

- In `Project/Game/Components/Player.cpp`, look for the implementation of `void CPlayerComponent::InitializeLocalPlayer()` and find the section in it where the shoot input action is set up, which should look like this:
```
// Register the shoot action
m_pInputComponent->RegisterAction("player", "shoot", [this](int activationMode, float value)
{
	// Only fire on press, not release
	if (activationMode == eAAM_OnPress)
	{
		if (ICharacterInstance* pCharacter = m_pAnimationComponent->GetCharacter())
		{
			IAttachment* pBarrelOutAttachment = pCharacter->GetIAttachmentManager()->GetInterfaceByName("barrel_out");

			if (pBarrelOutAttachment != nullptr)
			{
				QuatTS bulletOrigin = pBarrelOutAttachment->GetAttWorldAbsolute();

				SEntitySpawnParams spawnParams;
				spawnParams.pClass = gEnv->pEntitySystem->GetClassRegistry()->GetDefaultClass();

				spawnParams.vPosition = bulletOrigin.t;
				spawnParams.qRotation = bulletOrigin.q;

				const float bulletScale = 0.05f;
				spawnParams.vScale = Vec3(bulletScale);

				// Spawn the entity
				if (IEntity* pEntity = gEnv->pEntitySystem->SpawnEntity(spawnParams))
				{
					// See Bullet.cpp, bullet is propelled in  the rotation and position the entity was spawned with
					pEntity->CreateComponentClass<CBulletComponent>();
				}
			}
		}
	}
});
```
Let's update the shoot logic so that it only gets triggered when the player is not reloading.

- Wrap the shoot input action logic in an `if (!_isReloading)` condition:
```
// Register the shoot action
m_pInputComponent->RegisterAction("player", "shoot", [this](int activationMode, float value)
{
	if (!_isReloading)
	{
		// Only fire on press, not release
		if (activationMode == eAAM_OnPress)
		{
			if (ICharacterInstance* pCharacter = m_pAnimationComponent->GetCharacter())
			{
				IAttachment* pBarrelOutAttachment = pCharacter->GetIAttachmentManager()->GetInterfaceByName("barrel_out");

				if (pBarrelOutAttachment != nullptr)
				{
					QuatTS bulletOrigin = pBarrelOutAttachment->GetAttWorldAbsolute();

					SEntitySpawnParams spawnParams;
					spawnParams.pClass = gEnv->pEntitySystem->GetClassRegistry()->GetDefaultClass();

					spawnParams.vPosition = bulletOrigin.t;
					spawnParams.qRotation = bulletOrigin.q;

					const float bulletScale = 0.05f;
					spawnParams.vScale = Vec3(bulletScale);

					// Spawn the entity
					if (IEntity* pEntity = gEnv->pEntitySystem->SpawnEntity(spawnParams))
					{
						// See Bullet.cpp, bullet is propelled in  the rotation and position the entity was spawned with
						pEntity->CreateComponentClass<CBulletComponent>();
					}
				}
			}
		}
	}
});
``` 

Next, let's update the logic so that the player's available ammo is decremented when they fire, and if it runs out then the reload timer starts.

- In the shoot logic, after the bullet is spawned, update the logic so that the available ammo is decremented and the reload starts if no ammo is left:
```
// Register the shoot action
m_pInputComponent->RegisterAction("player", "shoot", [this](int activationMode, float value)
{
	if (!_isReloading)
	{
		// Only fire on press, not release
		if (activationMode == eAAM_OnPress)
		{
			if (ICharacterInstance* pCharacter = m_pAnimationComponent->GetCharacter())
			{
				IAttachment* pBarrelOutAttachment = pCharacter->GetIAttachmentManager()->GetInterfaceByName("barrel_out");

				if (pBarrelOutAttachment != nullptr)
				{
					QuatTS bulletOrigin = pBarrelOutAttachment->GetAttWorldAbsolute();

					SEntitySpawnParams spawnParams;
					spawnParams.pClass = gEnv->pEntitySystem->GetClassRegistry()->GetDefaultClass();

					spawnParams.vPosition = bulletOrigin.t;
					spawnParams.qRotation = bulletOrigin.q;

					const float bulletScale = 0.05f;
					spawnParams.vScale = Vec3(bulletScale);

					// Spawn the entity
					if (IEntity* pEntity = gEnv->pEntitySystem->SpawnEntity(spawnParams))
					{
						// See Bullet.cpp, bullet is propelled in  the rotation and position the entity was spawned with
						pEntity->CreateComponentClass<CBulletComponent>();

						_availableAmmo--;

						if (_availableAmmo == 0)
						{
							_isReloading = true;
							_lastReloadStartTimeSeconds = gEnv->pTimer->GetFrameStartTime().GetSeconds();
						}
					}
				}
			}
		}
	}
});
```

The last thing we need to do for the reload functionality is to refill the player's ammo when reloading finishes, and allow them to shoot again.

- In `Project/Game/Components/Player.cpp`, look for the implementation of `void CPlayerComponent::ProcessEvent(const SEntityEvent& event)` and find the event case in it where the player component updates, which should look like this:
```
case Cry::Entity::EEvent::Update:
{
	// Don't update the player if we haven't spawned yet
	if(!m_isAlive)
		return;
	
	const float frameTime = event.fParam[0];

	// Start by updating the movement request we want to send to the character controller
	// This results in the physical representation of the character moving
	UpdateMovementRequest(frameTime);

	// Process mouse input to update look orientation.
	UpdateLookDirectionRequest(frameTime);

	// Update the animation state of the character
	UpdateAnimation(frameTime);

	if (IsLocalClient())
	{
		// Update the camera component offset
		UpdateCamera(frameTime);
	}
}
break;
```
- At the end of the case, add some code to finish reloading if the reload duration has passed, and refill the player's ammo:
```
case Cry::Entity::EEvent::Update:
{
	// Don't update the player if we haven't spawned yet
	if(!m_isAlive)
		return;
	
	const float frameTime = event.fParam[0];

	// Start by updating the movement request we want to send to the character controller
	// This results in the physical representation of the character moving
	UpdateMovementRequest(frameTime);

	// Process mouse input to update look orientation.
	UpdateLookDirectionRequest(frameTime);

	// Update the animation state of the character
	UpdateAnimation(frameTime);

	if (IsLocalClient())
	{
		// Update the camera component offset
		UpdateCamera(frameTime);
	}

	if (_isReloading)
	{
		auto reloadDuration = gEnv->pTimer->GetFrameStartTime().GetSeconds() - _lastReloadStartTimeSeconds;

		if (reloadDuration >= _reloadDurationSeconds)
		{
			_isReloading = false;
			_availableAmmo = _maxAmmo;
		}
	}
}
break;
```

The ammo limit and reload functionality are now complete! If you rebuild and run the game now, you should find that, after firing 10 shots, you must wait 2 seconds before you can fire again.

# Activate the HUD

Now, let's use CRYMIUM to activate the HUD when a new game is started.
We can do this by modifying the `NewGameCefQueryHandler` class we added in [Tutorial 2](https://github.com/JonnyOrman/CRYMIUM/wiki/Tutorial-2:-Creating-a-menu).

- In the Solution Explorer, find `Project/Game/GamePlugin.h`.
- Open `Project/Game/GamePlugin.h`, and find the `NewGameCefQueryHandler` class:
```
class NewGameCefQueryHandler : public ICefQueryHandler
{
public:
	NewGameCefQueryHandler(IUiCloser* uiCloser) : _uiCloser(uiCloser) {}
	
	bool CanHandle(const std::string& request) override
	{
		return  request == "new-game";
	}
	
	void Handle(const std::string& request) override
	{
		gEnv->pConsole->ExecuteString("map example s", false, true);
		_uiCloser->Close();
	}

private:
	IUiCloser* _uiCloser;
};
```
- Update the class so that we use `IUiActivator` to activate the HUD UI when a new game is started:
```
class NewGameCefQueryHandler : public ICefQueryHandler
{
public:
	NewGameCefQueryHandler(
		IUiCloser* uiCloser,
		IUiActivator* uiActivator
	)
		:
		_uiCloser(uiCloser),
		_uiActivator(uiActivator)
	{}

	bool CanHandle(const std::string& request) override
	{
		return  request == "new-game";
	}

	void Handle(const std::string& request) override
	{
		gEnv->pConsole->ExecuteString("map example s", false, true);
		_uiCloser->Close();
		_uiActivator->Activate("HUD");
	}

private:
	IUiCloser* _uiCloser;
	IUiActivator* _uiActivator;
};
```
- In the Solution Explorer, find `Project/Game/GamePlugin.cpp`.
- Open `Project/Game/GamePlugin.cpp`, and find where `NewGameCefQueryHandler` is initialised:
```
_newGameCefQueryHandler = std::make_unique<NewGameCefQueryHandler>(_crymiumContainer->GetUiCloser());
```
- Provide `IUiActivator` to `NewGameCefQueryHandler` via its constructor:
```
_newGameCefQueryHandler = std::make_unique<NewGameCefQueryHandler>(
	_crymiumContainer->GetUiCloser(), 
	_crymiumContainer->GetUiActivator());
```

The HUD will now be activated when you start a new game. However, you will not be able to see it yet.

# Display the player's available ammo on the HUD

We now need to update the game code so that the player's ammo data is passed to the HUD.
We can do this by using CRYMIUM's `IJavaScriptFunctionExecutor` interface to execute the JavaScript functions that update the HUD.

- Find the headers at the top of `Project/Game/Components/Player.h`:
```
#include <array>
#include <numeric>

#include <CryEntitySystem/IEntityComponent.h>
#include <CryMath/Cry_Camera.h>

#include <ICryMannequin.h>
#include <CrySchematyc/Utils/EnumFlags.h>

#include <DefaultComponents/Cameras/CameraComponent.h>
#include <DefaultComponents/Physics/CharacterControllerComponent.h>
#include <DefaultComponents/Geometry/AdvancedAnimationComponent.h>
#include <DefaultComponents/Input/InputComponent.h>
#include <DefaultComponents/Audio/ListenerComponent.h>
```
- Add `#include <Crymium/JavaScript/Core/IJavaScriptFunctionExecutor.h>` so that we can use the `IJavaScriptFunctionExecutor` interface:
```
#include <array>
#include <numeric>

#include <CryEntitySystem/IEntityComponent.h>
#include <CryMath/Cry_Camera.h>

#include <ICryMannequin.h>
#include <CrySchematyc/Utils/EnumFlags.h>

#include <DefaultComponents/Cameras/CameraComponent.h>
#include <DefaultComponents/Physics/CharacterControllerComponent.h>
#include <DefaultComponents/Geometry/AdvancedAnimationComponent.h>
#include <DefaultComponents/Input/InputComponent.h>
#include <DefaultComponents/Audio/ListenerComponent.h>
#include <Crymium/JavaScript/Core/IJavaScriptFunctionExecutor.h>
```
- Find the private section that we added to the bottom of `CPlayerComponent` earlier:
```
private:
	int _maxAmmo;
	int _availableAmmo;
	bool _isReloading;
	float _reloadDurationSeconds;
	float _lastReloadStartTimeSeconds;
};
```
- Add an `IJavaScriptFunctionExecutor` field to it:
```
private:
	int _maxAmmo;
	int _availableAmmo;
	bool _isReloading;
	float _reloadDurationSeconds;
	float _lastReloadStartTimeSeconds;
	
	IJavaScriptFunctionExecutor* _javaScriptFunctionExecutor;
};
```
- Find the default `CPlayerComponent` constructor:
```
CPlayerComponent() = default;
```
- Add a new constructor after it that takes `IJavaScriptFunctionExecutor` as a parameter:
```
CPlayerComponent() = default;
CPlayerComponent(IJavaScriptFunctionExecutor* javaScriptFunctionExecutor) : _javaScriptFunctionExecutor(javaScriptFunctionExecutor) {}
```
- In `Project/Game/GamePlugin.cpp`, find the line where `CPlayerComponent` is created:
```
CPlayerComponent* pPlayer = pPlayerEntity->GetOrCreateComponentClass<CPlayerComponent>();
```
- Update this line to use our new constructor by injecting `IJavaScriptFunctionExecutor` into it:
```
CPlayerComponent* pPlayer = pPlayerEntity->GetOrCreateComponentClass<CPlayerComponent>(_crymiumContainer->GetJavaScriptFunctionExecutor());
```

`CPlayerComponent` now has access to `IJavaScriptFunctionExecutor`. Let's use it to call our JavaScript functions.

- In `Project/Game/Components/Player.cpp`, find where we set the initial field values at the bottom of `void CPlayerComponent::Initialize()`:
```
	_maxAmmo = 10;
	_availableAmmo = _maxAmmo;
	_isReloading = false;
	_reloadDurationSeconds = 2.f;
	_lastReloadStartTimeSeconds = 0.f;
}
```
- After setting the field values, use `IJavaScriptFunctionExecutor` to call the `setMaxAmmo` and `updateAmmo` JavaScript functions to send the max ammo and available ammo to the HUD:
```
_maxAmmo = 10;
_availableAmmo = _maxAmmo;
_isReloading = false;
_reloadDurationSeconds = 2.f;
_lastReloadStartTimeSeconds = 0.f;

auto setMaxAmmoParameters = std::vector<std::string>();
setMaxAmmoParameters.push_back(std::to_string(_maxAmmo));
_javaScriptFunctionExecutor->Execute("setMaxAmmo", setMaxAmmoParameters);

auto updateAmmoParameters = std::vector<std::string>();
updateAmmoParameters.push_back(std::to_string(_availableAmmo));
_javaScriptFunctionExecutor->Execute("updateAmmo", updateAmmoParameters);
}
```
- Find the part of the shoot action registration where we decrement the available ammo:
```
_availableAmmo--;

if (_availableAmmo == 0)
{
	_isReloading = true;
	_lastReloadStartTimeSeconds = gEnv->pTimer->GetFrameStartTime().GetSeconds();
}
```
- Add a call to the `updateAmmo` JavaScript function to set the updated available ammo:
```
_availableAmmo--;

if (_availableAmmo == 0)
{
	_isReloading = true;
	_lastReloadStartTimeSeconds = gEnv->pTimer->GetFrameStartTime().GetSeconds();
}

auto updateAmmoParameters = std::vector<std::string>();
updateAmmoParameters.push_back(std::to_string(_availableAmmo));
_javaScriptFunctionExecutor->Execute("updateAmmo", updateAmmoParameters);
```
- In `void CPlayerComponent::ProcessEvent(const SEntityEvent& event)` find where we added the finish reloading code in the update case:
```
if (_isReloading)
{
	auto reloadDuration = gEnv->pTimer->GetFrameStartTime().GetSeconds() - _lastReloadStartTimeSeconds;

	if (reloadDuration >= _reloadDurationSeconds)
	{
		_isReloading = false;
		_availableAmmo = _maxAmmo;
	}
}
```
- Add a call to `updateAmmo` here so that the restored ammo is sent to the HUD when reloading finishes:
```
if (_isReloading)
{
	auto reloadDuration = gEnv->pTimer->GetFrameStartTime().GetSeconds() - _lastReloadStartTimeSeconds;

	if (reloadDuration >= _reloadDurationSeconds)
	{
		_isReloading = false;
		_availableAmmo = _maxAmmo;

		auto updateAmmoParameters = std::vector<std::string>();
		updateAmmoParameters.push_back(std::to_string(_availableAmmo));
		_javaScriptFunctionExecutor->Execute("updateAmmo", updateAmmoParameters);
	}
}
```
- Rebuild the solution.

Everything should now be in place for the HUD to work.
When you start a new game, you should see a green bar in the bottom left corner of the screen, and a counter next to it showing how much ammo is left.
As you fire, the green bar will get smaller, and the counter will go down. When you run out of ammo and reloading finishes, the bar and counter will refill.