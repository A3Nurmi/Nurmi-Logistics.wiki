# CBA Settings

| Variable Name | Description | Default |
| --- | --- | --- |
| NURMI_NL_DeleteWhenEmpty | Should the action be hidden from interaction menu, when all vehicles have been spawned | `false` |
| NURMI_NL_UseGlobalAmount | Will the amount of vehicles be same for all objects in side, or are they specific for object | `true` |
| NURMI_NL_ActionCondition | Choose how can access the interactions (Everyone / Group Leaders / Synchronized Players) | `0` (Everyone) |
| NURMI_NL_BriefingNotes_OPFOR | Will the briefing notes be shown to OPFOR side | true |
| NURMI_NL_BriefingNotes_BLUFOR | Will the briefing notes be shown to BLUFOR side | true |
| NURMI_NL_BriefingNotes_INDEPENDENT | Will the briefing notes be shown to INDEPENDENT side | true |
| NURMI_NL_SearchTime | How frequently should the function search for nearby vehicles around the object(s) | `10` |
| NURMI_NL_SearchRadius | What's the maximum distance where vehicle can be from the object | `50` |
| NURMI_NL_RearmTime | Time that rearming takes | `10` |
| NURMI_NL_RearmRadius | What's the maximum distance where vehicle can be from the object | `40` |
| NURMI_NL_debug | Set debug for the mission, if set to `true` some values will be upload to the report file | `false` |

# Public Variables

| Variable Name | Description | Default |
| --- | --- | --- |
| NURMI_NL_ActionObjects | Hashmap containing all object(s) that have spawn action added to them | `[[WEST,[]], [EAST,[]], [INDEPENDENT,[]], [CIVILIAN,[]]]` |
| NURMI_NL_RearmObjects | Hashmap containing all object(s) were vehicles can rearm | `[[WEST,[]], [EAST,[]], [INDEPENDENT,[]], [CIVILIAN,[]]]` |
| NURMI_NL_VehicleMagazines | Hashmap containing all vehicle types and their magazines, detected in the mission | `[]` |
| NURMI_NL_VehiclesEast | Hashmap containing all spawnable vehicle and their amount for East | `[]` |
| NURMI_NL_VehiclesWest | Hashmap containing all spawnable vehicle and their amount for West | `[]` |
| NURMI_NL_VehiclesIndependent | Hashmap containing all spawnable vehicle and their amount for Independent | `[]` |
| NURMI_NL_VehiclesCivilian | Hashmap containing all spawnable vehicle and their amount for Civilian | `[]` |