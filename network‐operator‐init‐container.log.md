```
I0812 20:39:31.119412       1 app.go:96] "start network-operator-init-container" Options={"NodeName":"aks-user-12248297-vmss000000","ConfigMapName":"ofed-init-container-config","ConfigMapNamespace":"network-operator","ConfigMapKey":"config.json","LogConfig":{"format":"text","flushFrequency":"5s","verbosity":0,"options":{"text":{"infoBufferSize":"0"},"json":{"infoBufferSize":"0"}}}} Version="master@git(), commit:unknown commit, date:unknown date"
I0812 20:39:31.144667       1 app.go:136] "network-operator-init-container configuration" config="{\"safeDriverLoad\":{\"enable\":false,\"annotation\":\"nvidia.com/ofed-driver-upgrade.driver-wait-for-safe-load\"}}"
I0812 20:39:31.144692       1 app.go:139] "safe driver loading is disabled, exit"
```