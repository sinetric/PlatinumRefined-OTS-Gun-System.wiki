# Welcome to the PlatinumRefined-OTS-Gun-System wiki!

Thanks for buying our gun-system, this wiki will go over the configurations and customizations you can do with our system.

* General Configurations
* Gun Configurations
* Marker Loader Module
* Projectile Loader Module
* Gore Module

These above are the only one you can mess around with, if you mess around with the other modules it might cause some issues.

Made by Mememoxzine#9290

**DO NOT ATTEMPT TO SHARE YOUR KEY OR SHARE THE GUN SYSTEM, DOING SO WILL GET YOUR KEY AND USERNAME BLACKLISTED FROM OUR DATABASE**

***


# General Configurations

The system comes up with settings that you can change to your liking, to fit your expected gameplay.

``` lua
local configmodule = {
	
	--// MAIN, PLEASE EDIT WISELY \\--
	
	RigType = Enum.HumanoidRigType.R15, --// Any character that does not have this RigType will experience an error
	AllowDataManipulation = false, --// BOOL | Very critical, putting this on true may allow exploiters to manipulate/edit data configurations on your weapons (e.g Increasing damage, Increasing firerate)
	
	--// RENDERING
	
	EnableEnemyHealthDisplay = true,
	EnemyHealthDisplayDuration = 5,
	
	GunUI3DEnabled = true, --// 3D UI
	
	MaxProjectileLimit = 200, --// POSITIVE NUMBER | Bigger and more chaotic games may need more projectile limit
	DefaultProjectileLastTime = 15, --// INTEGER | Anything below -1 will make it not disappear until it hits (unless they are REALLY far away)
	ProjectileList = {
		Bullet = PL:newProjectile(ProjectileFolder.Bullet),
	}, --// TABLE (S) | List of projectiles that can be spawned and their directory paths, put them under ProjectileLoader.Projectiles
	DisplayGunPointIndicator = true, --// BOOLEAN (true/false) | Displays little circles that indicate where guns are pointed at
	DisplayGunMissIndicator = false, --// BOOLEAN (true/false) | Displays little circles that indicate where missed bullets went (NOT RELATED TO GORE)
	
	MaxMarkerLimit = 50,
	
	ServerInstructedMarkerSetToOneClient = false, --// BOOL (true/false) (S) | Determines whether the markers that the server instructed the client to render would be able to be rendered by other clients
	
	ServerInstructedProjectileSetToOneClient = false, --// BOOL (true/false) (S) | Determines whether the projectiles that the server instructed the client to render would be able to be rendered by other clients	
	
	--// MOVEMENT SYSTEM
	
	BaseSpeed = 16,
	
	RunKeybind = Enum.KeyCode.LeftShift,
	RunMultiplier = 1.5,
	RunLERPALPHA = 0.3,
	
	CrouchKeybind = Enum.KeyCode.C,
	CrouchLERPALPHA = 0.3,
	CrouchMultiplier = 0.5,
	
	GetUpKeybind = Enum.KeyCode.X,
	GetUpLERPALPHA = 0.3,
	ProneMultiplier = 0.2,
	
	AtEaseKeybind = Enum.KeyCode.F, --// WIP, IT DOES NOTHING AS OF NOW
	CanShootWhileAtEase = false, --// WIP, IT DOES NOTHING AS OF NOW
	
	CustomMovements = {
		Dash = {
			Input = Enum.KeyCode.E,
			Name = "Dash", -- Must be the same name as the module over in ServerScriptService
		},
		Slide = {
			Input = Enum.KeyCode.LeftControl,
			Name = "Slide", -- Must be the same name as the module over in ServerScriptService
		},
	},
	
	--[[
		All custom movements should be configurable in their respective modules (S)
		
		@ GunSystemHandler.MovementSystem.CustomMovements
	]]
	
	
	--// GORE SYSTEM
	
	GoreEnabled = false,
	
	MaxBloodLimit = 1500,
	BloodLastTime = 10,
	BloodEmissionRate = 2,
	BloodFlowSpeed = 3,
	
	GoreSystemGibModels = { --// GIB MODELS MUST BE PRESENT UNDER GORE MODULE
		"Head",
	},
	
	--// PART FRACTURE MODULE, UNUSED
	
	DebrisDespawn = true,
	DebrisDespawnDelay = 10,
	WeldDebris = false,
	AnchorDebris = false,
	
	--// BULLET HOLE
	
	BulletCloseBaseTransparency = 0.2, --// 0 <= x <= 1
	BulletCloseIntensity = 1, --// Whenever a bullet nearly hits a player, their camera darkens
	BulletCloseDistance = 15, --// The distance, in studs
}
```

These are the default configurations and are subject to change, heres a detailed explanation for most of the non-self-explanatory settings.

_**Main category:**_
* **AllowDataManipulation** determines whether the server will allow spoofed data (manipulated data) from the client, this setting is currently experimental

_**Rendering category:**_
*  The **projectile list** is a dictionary of projectiles that have been loaded, you can add new projectiles by doing this

![Making a new projectile](https://i.gyazo.com/0c5746113e7b9eb3edfae4759c5a10ba.gif)

A more in-depth explanation about projectiles will be at the Projectiles section

_**Movement system category:**_
* **BaseSpeed** is the normal walkspeed of the player, and the multipliers are what the base speed will be multiplied by when doing such action; When you're sprinting, your walkspeed will be the (BaseSpeed * SprintMultiplier)

_**Gore system category:**_
* **GoreSystemGibModels** list is a dictionary that determines which character body parts can be mutilated, make sure the body parts you insert here have their specific models under GoreModule





***

# Gun Configurations

```lua
local module = {
	AimmingOffset = {
		X = 2,
		Y = 2,
		Z = 2,
		
		ZMin = 1,
		ZMax = 2,
	},
	CamOffset = {
		X = 2,
		Y = 1.5,
		Z = 5,
		
		ZMin = 3,
		ZMax = 8,
	},
	
	CrosshairSpread = {
		Aimming = 0.01,
		Default = 0.1,
	},
	
	Recoil = {
		MaxX = 24,
		MaxY = 16,
		MaxZ = 16,

		MinX = 24,
		MinY = -16,
		MinZ = -16,
	},
	
	GunSpread = {
		X = 0.3,
		Y = 0.3,
		Z = 0.3,
	},
	
	Damage = {
		Legs = 13,
		Limb = 13,
		Torso = 17,
		Head = 25,
	},
	
	ReloadTime = 3,
	
	Mode = "Auto", --// Semi, Auto, Burst
	BulletsPerShoot = 5,
	BurstAmount = 3, --// Only works with burst
	
	isShotgun = true,
	ShotgunPumpTime = 0.9,
	ShotgunInsertTime = 0.3,
	
	Range = 999,
	Firerate = 200, --// The higher, the faster | (60/Firerate)
	
	Projectile = "Bullet",
	BulletHole = "BulletHole", --// The name of the bullet hole under MarkerLoader.Marker
	
	AIMFOV = 60,
	DefaultFOV = 70,
	
	RecoilUpdateIncrement = 0.5,
	RecoilDecayIncrement = 0.05,
	
	CamOffsetIncrement = 0.5,
	AimmingTurnLinearInterpolation = 1,
	TorsoTurnLinearInterpolation = 0.5,
	CameraUpdateLinearInterpolation = 0.2,
}

return module
```

* **AimmingOffset** and CamOffset determines the camera offset position when aimming and when not aimming
* **CrosshairSpread** determines the offset spread on the crosshairs
* **GunSpread**; self explanatory
* **Recoil Max** determines the maximum recoil gain, and the min determines the minimum recoil gain.



* **Projectile and BulletHole** determines the type of projectile and bullethole the gun uses, this projectile must be under projectile loader and the bullethole should be under marker loader



* **RecoilUpdateIncrement** determines the linear interpolation alpha of recoil gain
* **RecoilDecayIncrement** determines the linear interpolation alpha of recoil loss/decay
* **CamOffsetIncrement** determines the linear interpolation alpha of cam offset movement
* **AimmingTurnLinearInterpolation** determines the linear interpolation alpha of aimming
* **TorsoTurnLinearInterpolation** determines the linear interpolation alpha of the players torso turning
* **CameraUpdateLinearInterpolation** determines the linear interpolation alpha of the camera updating position


***



## Beyond this point, it is recommended to have previous scripting experience with modules and Lua in general [!]




***



# MarkerLoader


In order to edit markers, you need to open the specific modules in MarkerModule folder that have the same name as the marker that is in the Marker folder.

![image](https://user-images.githubusercontent.com/79014070/160636979-a84e5052-83e2-43cd-8b52-a73796f82a6a.png)

I'm going to be editing BulletHole marker, I can go ahead and open the BulletHole module and I should be able to edit it.

```lua
local module = {
	OverrideLimit = false,
	LastingTime = 5, 
}

function module:Emit(newMarker)
	newMarker.ParticleEmitter.Acceleration = Vector3.new(math.random(-15, 15), -8, math.random(-15, 15))
	task.wait(0.2)
	newMarker.ParticleEmitter.Enabled = false
end

return module
```

These can be edited:
* **OverrideLimit** determines whether the marker should override marker spawn limit
* **LastingTime** determines how long the marker will last

* function **Emit()** fires every time a marker is spawned and the requirer specifically wants to start/emit the marker (newMarker: Instance (an instance of a marker that want to be emitted/started)

An example of making a new marker: https://youtu.be/7CSMsQuNfPc

**The lag had nothing to do with the gun system**



***



# Projectile Loader Module

Making a new projectile: https://youtu.be/2k_rOiw8mPw

Just like MarkerLoader, you must have the name of the Projectile and also have a module script with the same name of it in ProjectileModules.

Module script from the video:
```lua
local module = {
	Velocity = 300, --// Speed of the bullet
	PenetrationIntensity = 30, --// Each roblox material has different penetration resistance, it will penetrate if the intensity is higher than the resistance
	Events = {
		OnHit = true, --// Call the function? (BOOL) | Calls everytime a part is hit
		OnDespawn = true, --// Call the function? (BOOL) | RECOMMENDED NIL, otherwise it will delay the despawning
	},
}

function OnHitFunc(hitData, proj)
	--[[
		{
		isHitCharacter = boolean,
		HitNormal = RaycastResult.Normal,
		HitPosition = RaycastResult.Position,
		HitInstance = RaycastResult.Instance
		isHit = boolean,
		timeTakenToHit = (startPos - hitPosition).Magnitude/Velocity
		}
	]]
	
	print(hitData)
	
	if (hitData.HitPosition - workspace.CurrentCamera.CFrame.Position).Magnitude < 30 then
		if hitData.isHitCharacter then
			local part = Instance.new("Part")
			part.Parent = hitData.HitInstance
			part.CanQuery = false
			part.Transparency = 1
			part.Position = hitData.HitPosition
			part.Size = Vector3.new(0.01, 0.01, 0.01)

			local randomSound = script.Parent.Parent.Projectiles[script.Name]["Flesh" .. tostring(math.random(1, 4))]:Clone()
			randomSound.Parent = part

			randomSound:Play()

			game.Debris:AddItem(part, randomSound.TimeLength)
		else
			local part = Instance.new("Part")
			part.Parent = hitData.HitInstance
			part.CanQuery = false
			part.Transparency = 1
			part.Position = hitData.HitPosition
			part.Size = Vector3.new(0.01, 0.01, 0.01)

			local randomSound = script.Parent.Parent.Projectiles[script.Name]["Whiz" .. tostring(math.random(1, 4))]:Clone()
			randomSound.Parent = part

			randomSound:Play()

			game.Debris:AddItem(part, randomSound.TimeLength)
		end
	end
	
	--[[local explosion = Instance.new("Explosion")
	explosion.Parent = hitData.HitInstance
	explosion.Position = hitData.HitPosition
	explosion.Visible = true]]
end

function OnDespawnFunc()
	
end

function OnProject(startPos, endPos, projectile, hitData)
	local newBv = Instance.new("BodyVelocity")
	newBv.Parent = projectile
	newBv.Velocity = (endPos - startPos).Unit * module.Velocity
	
	projectile.CFrame = CFrame.new(startPos, endPos)

	game.Debris:AddItem(projectile, (startPos - endPos).Magnitude/module.Velocity)
	
	task.spawn(function()
		task.wait((startPos - endPos).Magnitude/module.Velocity)

		if hitData then
			if hitData.isHit then
				OnHitFunc(hitData, projectile)
			end
		end
		
		if module.Events.OnDespawn then
			OnDespawnFunc()
		end
	end)
end

function module:Project(...)
	--print(...)
	OnProject(...)
end

return module

```

OnDespawn is currently experimental.

OnHit and OnDespawn has their corresponding functions inside the module, you can do anything with it, really.