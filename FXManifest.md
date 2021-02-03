### Lua Example
```lua
resource_manifest_version '44febabe-d386-4d18-afbe-5e627f4af937'

description 'MyAddon'
version '0.1'

client_scripts {
	"config.lua",
	"client.lua"
}

server_scripts {
	"@mysql-async/lib/MySQL.lua",
	"server.lua"
}
```
