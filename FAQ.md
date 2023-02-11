# 1. Can’t connect to server hosting locally
This issue occurs due to loopback restrictions on Windows 10 UWP apps. To lift this restriction, launch Windows PowerShell as an administrator and run the following:
```ps
CheckNetIsolation LoopbackExempt -a -n="Microsoft.MinecraftUWP_8wekyb3d8bbwe"
```

# 1. Failed to bind server on [${this.options.host}]/${this.options.port}, is the port free?
- Check the port free
- This may due to your os, prismarine's protocol doesn't support to run in Ubuntu 
