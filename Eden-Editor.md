# Object Attributes
Each vehicle in a scenario will have following custom attributes.

![](https://i.gyazo.com/99a00fb085b77cc2e4fe2e9b269cd46c.png)
<br/>
| Variable Name | Description | Default |
| --- | --- | --- |
| Amount of Rearms | Amount of rearms for this vehicle (-1 for infinite) | -1 |
| Skip Object | If set true will skip the object when getting it's ammo and adding it to the public variable. Should be set to true if object is an decoration and not used by player(s) in the mission. | false |
<br/>

# Modules
- **Main Module** (NL_ModuleMain)
> Main module that initialize the mods main functions for the designated object(s)<br/>
> <br/>
![](https://i.gyazo.com/7aa784b95bd744fb7671474908f9fdae.png)
- **Add Vehicle** (NL_ModuleVehicle)
> Add ability to spawn additional vehicles<br/>
> Must be synchronized to the main module<br/>
> <br/>
![](https://i.gyazo.com/0d870f1c95c57ecec73524ebe415d232.png)
- **Add Loadout** (NL_ModuleLoadout)
> Add ability to change player loadout<br/>
> Must be synchronized to the main module<br/>
> <br/>
![](https://i.gyazo.com/2cfc085390b03df91bfd724c679d35f9.png)
- **Add Supplie** (NL_ModuleSupplie)
> Add ability to spawn additional supplie box's<br/>
> Must be synchronized to the main module<br/>
> <br/>
![](https://i.gyazo.com/8ae8a6a16dc041d6688af2aa52f87242.png)
- **Add Rearm** (NL_ModuleRearm)
> Add ability to rearm vehicles for side<br/>
> Unlike other modules in the mod, dont synchronize this to the main module<br/>
> <br/>
![](https://i.gyazo.com/6ffbced790a77350dbbf54f33b5864ef.png)<br/>
<br/>

# Module Variables
| Variable Name | Description | Default |
| --- | --- | --- |
| ClassName | Classname of the vehicle, without quotation marks | ` ` |
| Custom Name| Custom name for the vehicle, without quotation marks (OPTIONAL) | ` ` |
| Amount of Vehicles | Amount of vehicles that can be spawned (-1 for infinite) | `-1` |
| Amount of Rearms | Amount of rearms for each spawned vehicle (-1 for infinite) | `-1` |
| Custom Position| Array containing custom position(s), to spawn the vehicle. **Array can contain any combination of the following: objects, position2D, PositionAGL, marker** (OPTIONAL) | `[]` |
| Custom Code| Custom code to be executed when action is used. Params passed to code are [_object, _vehicle], where _object references to the object action is attaced to. **Code will be executed on the server. Except in the Add Loadout module, were it will be executed locally** (OPTIONAL) | `nil` |
| Create Marker | Create "vehicle depot" marker(s) for the specified side | `true` |
<br/>

# Example setup of the modules
![](https://i.gyazo.com/6c35eb4399b53de17056dafe96f480f9.png)