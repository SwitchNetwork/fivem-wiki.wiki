### Lua Example
```lua
local example = function(title, subject, msg, icon, iconType)
	SetNotificationTextEntry('STRING')
	AddTextComponentSubstringWebsite(msg)
	SetNotificationMessage(icon, icon, false, iconType, title, subject)
	DrawNotification(false, false)
```

```lua
TriggerClientEvent('example', "Panic Button", "Code 99", msg, 'CHAR_CALL911', 0)
```

### Notification images

Index | Code Name | Image 
------------ | ------------- | -------------