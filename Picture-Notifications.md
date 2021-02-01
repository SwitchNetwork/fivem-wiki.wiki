### Lua Example
```lua
ShowAdvNotification("CHAR_CALL911", "Dispatch", "Emergency assistance", "Officer requires ~r~emergency assistance ~s~at ~y~".. streetname)
-- ShowAdvNotification(image, title, subtitle, message)
```

### Required Function
```lua
function ShowAdvNotification(image, title, subtitle, text)
	SetNotificationTextEntry("STRING");
	AddTextComponentString(text);
	SetNotificationMessage(image, image, false, 0, title, subtitle);
	DrawNotification(false, true);
end
```

***
### The notification images...

Image | Code Name
------------ | -------------
![](../blob/master/notifications/CHAR_ABIGAIL.png?raw=true) | CHAR_ABIGAIL