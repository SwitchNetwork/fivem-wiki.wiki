### Lua Example
```lua
RegisterNetEvent("YTBase:Notify_Advanced")
AddEventHandler("YTBase:Notify_Advanced", function(icon, type, sender, title, text)
    Citizen.CreateThread(function()
        Wait(1)
        SetNotificationTextEntry("STRING")
        AddTextComponentString(text)
        SetNotificationMessage(icon, icon, true, type, sender, title, text)
        DrawNotification(false, true)
        Citizen.Wait(60000)
    end)
end)
```

***
### The notification images...

Image | Code Name |
------------ | ------------- | -------------
![](../blob/master/notifications/CHAR_ABIGAIL.png?raw=true) | CHAR_ABIGAIL |