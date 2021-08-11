You can use the default config values to your advantage, if you also want to have the same value for a server as the default config value you can simple exclude the value in your own config. This way it will use the default config value

# Main config 
## Minimal
```
{}
```

## Full
```
{
    "listenTo": ":25565",
    "defaultStatus": {
        "name": "My Shield",
        "protocol": 755,
        "text": "Some proxy didnt proxy"
    },
    "numberOfWorkers": 10,
    "numberOfListeners": 1,
    "acceptProxyProtocol": false,
    "enablePrometheus": true,
    "prometheusBind": ":9100",
    "apiBind": "127.0.0.1:9090"
}
```

## Default values
```
{
    "listenTo": ":25565",
    "defaultStatus": {
        "name": "Ultraviolet",
        "protocol": 0,
        "text": "Some proxy didnt proxy"
    },
    "numberOfWorkers": 10,
    "numberOfListeners": 1,
    "acceptProxyProtocol": false,
    "enablePrometheus": true,
    "prometheusBind": ":9100",
    "apiBind": "127.0.0.1:9090"
}
```

# Server config 
## Minimal
```
{
    "domains": ["localhost"],
    "proxyTo": ":25566"
}
```

## Full
```
{
    "domains": ["localhost", "127.0.0.1", "0.0.0.0"],
    "proxyTo": ":25566",
    "proxyBind": "127.0.0.1",
    "dialTimeout": "1s",
    "useRealIPv2.4": false,
    "useRealIPv2.5": false,
    "realIPKeyPath": "",
    "sendProxyProtocol": false,
    "disconnectMessage": "Sorry, but the server is offline.",
    "cacheStatus": true,
    "validProtocol": 755,
    "cacheUpdateCooldown": "5s",
    "offlineStatus": {
        "name": "Minecraft 1.17",
        "protocol": 755,
        "text": "My awesome minecraft server"
    },
    "rateLimit": 5,
    "rateCooldown": "4s",
    "banListCooldown": "5m",
    "reconnectMsg": "Please reconnect to verify yourself",
    "stateUpdateCooldown": "10s"
}
```

## Default values
```
{
    "proxyBind": "",
    "dialTimeout": "1s",
    "useRealIPv2.4": false,
    "useRealIPv2.5": false,
    "sendProxyProtocol": false,
    "disconnectMessage": "Sorry is offline.",
    "cacheStatus": false,
    "rateLimit": 5,
    "rateCooldown": "1s",
    "banListCooldown": "5m",
    "reconnectMsg": "Please reconnect to verify yourself",
    "stateUpdateCooldown": "1s"
}
```

# Status config
```
{
    "name": "Ultraviolet",
    "protocol": 755,
    "text": "Some offline server",
    "favicon": ""
}
```