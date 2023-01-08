# Admin
To add / modify vehicle amount for side:
- Select right variable for side `NURMI_NL_VehiclesEast, NURMI_NL_VehiclesWest, NURMI_NL_VehiclesIndependent, NURMI_NL_VehiclesCivilian`
- Get array containing vehicle names `keys NURMI_NL_VehiclesWest`
- Modify vehicle amount `NURMI_NL_VehiclesWest set ["vehicleName", _amount]`

***

# Mission Maker
If you need to get vehicle name and amount automaticly for side:
- Select right variable for side `NURMI_NL_VehiclesEast, NURMI_NL_VehiclesWest, NURMI_NL_VehiclesIndependent, NURMI_NL_VehiclesCivilian`
- Get vehicle name (hashMap key) and amount (hashMap value) `{_key = _y; _value = _x;} forEach NURMI_NL_VehiclesWest`